# Как работает сервис персональных предложений

## Контекст системы · C4, уровень 1

В границах задачи — интернет-магазин и сервис персональных предложений
(Offer Service). Согласия, CRM/лояльность, каталог и система акций — внешние,
для показа заменяются имитациями. Аналитика получает события.

```mermaid
flowchart LR
    buyer["Покупатель"] -->|Открывает корзину| shop["Интернет-магазин"]
    shop -->|Корзина и ID клиента| offers["Offer Service"]
    offers -->|Оффер или пустой ответ| shop
    offers -->|Согласие и opt-out| consent["Сервис согласий · внешняя"]
    offers -->|Профиль и история| crm["CRM / лояльность · внешняя"]
    offers -->|Категории, наличие, 18+| catalog["Каталог · внешняя"]
    offers -->|Акции и веса| promo["Система акций · внешняя"]
    offers -->|События| analytics["Аналитика"]
```

## Контейнеры · C2, выбранный вариант

Синхронный оркестратор: для MVP быстрее и дешевле. Вариант «события и кэш»
(очередь, кэш, фоновый воркер) отклонён: дороже запуск и сопровождение при
недоказанном эффекте пилота.

```mermaid
flowchart LR
    fe["Интернет-магазин Frontend/Backend"] -->|Sync REST UpdateCart| api["Offer Service · API / оркестратор"]
    api -->|Sync response: оффер / fallback| fe
    api -->|Sync REST| consent["Сервис согласий"]
    api -->|Sync REST| crm["CRM / лояльность"]
    api -->|Sync REST| catalog["Каталог"]
    api -->|Sync REST| promo["Система акций"]
    api -->|Async event| analytics["Аналитика"]
```

## Что происходит при открытии корзины

```mermaid
sequenceDiagram
    actor B as Покупатель
    participant S as Offer Service
    participant C as Согласия
    participant L as CRM/лояльность
    participant K as Каталог
    participant P as Акции
    participant A as Аналитика
    B->>S: UpdateCart(cart_id, user_id, session_id)
    S->>C: CheckConsent(user_id)
    C-->>S: consent, opt_out
    alt Нет согласия или opt-out
        S-->>B: Пустой ответ
    else Согласие есть
        S->>S: Проверка авторизации и однозначности ID
        alt ID отсутствует или неоднозначен
            S-->>B: Пустой ответ
        else ID подтверждён
            S->>L: GetProfile(user_id), таймаут 300 мс
            S->>K: GetCandidates(корзина, категории), таймаут 300 мс
            S->>P: GetPromos(candidate_ids), таймаут 300 мс
            S->>S: Фильтры: наличие, 18+, запрещённые, уже в корзине
            S->>S: Выбор акции с максимальным весом
            alt Интеграция задержалась или таймаут
                S->>S: Проверка разрешения на fallback
                alt Fallback разрешён
                    S-->>B: Неперсональное предложение
                else Не разрешён
                    S-->>B: Пустой ответ
                end
            else Все ответили
                S-->>B: PersonalOffer(offer_id, item_id, promo_id, expires_at)
            end
        end
    end
    B->>S: TrackEvents(показ/клик/заказ), async
    S->>A: SaveEvents(), batch
```

**Данные карточки:** offer_id, cart_id, user_id, товар, акция и вес, цена
по акции, is_fallback, статус, expires_at, причина отсутствия. Карточка одна,
неблокирующая, вне checkout; таймаут отрисовки 1 секунда.

**Состояния оффера:** не сформирован (нет согласия/ID), персональный показан,
fallback показан, пустой ответ (таймаут без разрешения, нет кандидатов),
добавлен в корзину. Состояние и причина фиксируются в журнале.

## Модель данных · ERD

Семь сущностей из ОМ2, ключи и типы:

| Таблица | Поля | Ключи и связи |
| --- | --- | --- |
| Offer | offer_id uuid, cart_id uuid, user_id text, promo_id uuid, item_id uuid, status enum, is_fallback boolean, created_at timestamptz, expires_at timestamptz | PK offer_id; FK promo_id → Promo, item_id → Catalog_Item |
| Offer_Event | event_id uuid, offer_id uuid, event_type enum (show, click, order, fallback, no_offer), request_id text, timestamp timestamptz, created_at timestamptz | PK event_id; FK offer_id → Offer |
| User_Consent | user_id text, has_consent boolean, opt_out boolean, updated_at timestamptz | PK user_id |
| Promo | id uuid, name text, description text, created_at timestamptz, updated_at timestamptz | PK id; веса приходят из имитации системы акций |
| Catalog_Item | id uuid, name text, description text, category_id uuid, created_at timestamptz, updated_at timestamptz | PK id; FK category_id → Category |
| Category | id uuid, name text, created_at timestamptz, updated_at timestamptz | PK id |
| Category_Adjacency | category_from_id uuid, category_to_id uuid, weight float, created_at timestamptz, updated_at timestamptz | FK обе → Category |

## Запуск и эксплуатация

| Решение | Как воспроизвести на показе |
| --- | --- |
| Где запустить | Один ноутбук: браузер и локальное приложение. Офферы, события и согласия — в SQLite, чтобы после перезапуска сохранялись состояние и журнал. |
| Нагрузка | Допущение: 10 человек на показе, по 3 действия в минуту ≈ 30 запросов/мин ≈ 0,5 запроса/с. Достаточно одного процесса приложения и одного файла БД. |
| Кто входит | Демо-аккаунты: покупатель (согласие есть), покупатель с opt-out, гость (без авторизации), поддержка (читает журнал и карточки, покупка недоступна). Сервер проверяет роль и владельца при каждом действии. |
| Как показать сбой | У имитации интеграции два режима: «работает» и «таймаут». Каждый таймаут пишется в журнал: время, offer_id, причина. После 3 таймаутов за 5 минут поддержка видит предупреждение «Интеграция недоступна»; когда в окне меньше 3, предупреждение гаснет. |
| Скорость ответа | Таймаут внешнего вызова 300 мс, отрисовка карточки ≤ 1 с. Не успели — пустой ответ или fallback по разрешению; покупка не блокируется. |

Справочные диаграммы из ОМ2: [C1/C2](../materials/c1-c2.png) · [Sequence](../materials/sequence.png) · [ERD](../materials/erd.png).

[Сценарий покупателя](task.md) · [Приёмка](acceptance.md)
