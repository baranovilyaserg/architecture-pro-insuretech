# Заметки к диаграмме event-driven

## Основные изменения
- Ввести центральный Event Bus (Kafka) — `Event Bus (Kafka)`.
- `ins-product-aggregator` публикует изменения каталога продуктов в топик `products.updated`.
- `core-app` и `ins-comp-settlement` подписываются на `products.updated` и поддерживают локальные реплики тарифов.
- `core-app` публикует события жизненного цикла полиса: `policy.created`, `policy.updated`.
- `ins-comp-settlement` подписывается на `policy.*` и формирует реестр для расчётов.

## Transactional Outbox
- Рекомендуется использовать Transactional Outbox в следующих местах:
  - `ins-product-aggregator`: когда агрегатор обновляет локальную БД (кеш/каталог) и гарантированно публикует событие об обновлении — запись в outbox и коммит в одной транзакции, после отдельный relay читает outbox и публикует в Kafka.
  - `core-app`: при создании полиса — запись в таблицу полисов + запись в outbox в одной транзакции.

## Топики
- `products.updated` — payload: productId, effectiveFrom, tarifs[], sourcePartner, timestamp
- `policy.created` — payload: policyId, customerId, productId, premium, issuedAt
- `policy.updated` — payload: policyId, status, updatedAt

## План миграции
1. Внедрить Kafka (dev → stage) и настроить топики `products.updated`, `policy.*`.
2. Реализовать Outbox table и relay в `ins-product-aggregator` (малый экспериент):
   - schema: outbox(id, aggregate_type, aggregate_id, payload, status, created_at, published_at)
   - relay читает статус = NEW и публикует, меняет на PUBLISHED.
3. Сделать публикацию product events в дополнение к текущему REST API (дублирование) — consumers пока будут читать REST.
4. Добавить подписчика в `core-app` и `ins-comp-settlement`, который обновляет локальные реплики при получении `products.updated`.
5. Плавно уменьшить частоту или отключить синхронные вызовы `core-app -> ins-product-aggregator` (15min) и `ins-comp-settlement -> ins-product-aggregator` (в ночном режиме) после подтверждения корректности реплик.
6. Аналогично подключить `policy.created` публикацию в `core-app` с Outbox; подписать `ins-comp-settlement`.
7. Настроить мониторинг: метрики outbox relay, consumer lag, error rates per partner.

## Дополнительно
- Оставить REST API как fallback и для ad-hoc запросов; перевести основные массовые обмены на Kafka.
- Для критичных операций (платежи) оставить синхронные интеграции с внешними платёжными сервисами, но с circuit-breaker.

