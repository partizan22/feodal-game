# Архітектура «Феодалів» — V1

Цей каталог описує узгоджену архітектуру реалізації першої версії гри. Тут визначено спільні механізми backend, контракти інфраструктури, збереження стану та конфігурацію. Правила гри знаходяться в [rules](../rules/), конкретні специфікації та завдання — у [specs](../specs/).

## Документи та порядок читання

1. [BACKEND_ARCHITECTURE.md](BACKEND_ARCHITECTURE.md) — загальний огляд backend: Model, EventContext, характеристики, DFS, тригери, worker, Game Time, API, інваріанти та критерії готовності інфраструктури.
2. [BASE_MODEL.md](BASE_MODEL.md) — контракт базового Model та EventContext: lifecycle, доступ до характеристик, lazy loading, створення/видалення, DFS, trigger checks і commit.
3. [RELATIONSHIPS_CONFIG.md](RELATIONSHIPS_CONFIG.md) — централізована декларація relationships, cardinality, SQL-проєкції, custom resolvers та напрямки DFS.
4. [WORKER_EVENTS_PERSISTENCE.md](WORKER_EVENTS_PERSISTENCE.md) — детальний контракт worker, двох черг, GameEvent, SQL-таблиць, snapshots, game_clock, помилок і API enqueue. Опис rewind залишено для сумісності структури даних; реалізація rewind — після MVP.
5. [GAME_CONFIG_FORMAT.md](GAME_CONFIG_FORMAT.md) — формат JSON-конфігурації стартових параметрів і балансу, декларативні value rules.

## Межі актуальності

Загальний огляд уточнюється тематичними документами: BASE_MODEL для контракту моделей, RELATIONSHIPS_CONFIG для декларації зв'язків, WORKER_EVENTS_PERSISTENCE для SQL, черг та ігрового часу. Конкретні доменні моделі описуються в Supabase; старі MODELS* і MODEL_RELATIONSHIPS не є актуальними специфікаціями та залишаються в початковому каталозі [docs](../../../docs/).

Під час впорядкування файли переміщені без редагування їхнього вмісту. Внутрішні посилання на старі назви й шляхи можуть потребувати окремого оновлення. Для навігації в цьому каталозі використовувати посилання вище.
