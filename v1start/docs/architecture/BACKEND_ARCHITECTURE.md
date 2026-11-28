# Феодали — актуальна backend-архітектура

Цей документ зводить в один актуальний опис прийняті рішення щодо реалізації backend першого прототипу. Він замінює попередні часткові архітектурні конспекти.

Документ не містить конкретного переліку моделей, їх характеристик, зв'язків і trigger-ів, а також не описує UI та систему користувацьких сповіщень.

## 1. Стек і загальний напрямок

Перший прототип backend реалізується на PHP. Основна причина — швидкість розробки й можливість легко змінювати доменну логіку під час активного проектування гри.

Backend будується навколо:
- довгоживучого CLI Game Worker;
- доменних Model з основною ігровою логікою;
- SQL persistence;
- окремого API/realtime шару;
- єдиного Game Time;
- послідовної обробки GameEvent.

Game Worker і realtime/WebSocket service є окремими довгоживучими процесами.

Архітектура першого прототипу свідомо оптимізується насамперед під коректність, прозорість поведінки, зручність debugging і простоту зміни правил. Передчасна оптимізація кількості завантажених моделей, SQL-запитів або cascade-викликів не є пріоритетом.

## 2. Основний принцип доменної архітектури

Основна ігрова логіка знаходиться в Model.

Model не обов'язково відповідає окремому видимому об'єкту гри. Модель може представляти:
- сутність ігрового світу;
- довготривалий процес;
- взаємодію кількох сутностей;
- persistent state конкретного відношення між двома або кількома сутностями.

Якщо певне відношення між моделями має власний persistent state, progress або lifecycle, для нього може створюватися окрема Model.

Якщо значення є лише похідним фактом поточного стану інших моделей, окрема relation-model не потрібна.

Не кожне поняття gameplay зобов'язане мати окрему backend Model. І навпаки, backend Model може не мати окремого gameplay-об'єкта.

## 3. Відповідальність Model

Model:
- зберігає власний game state;
- реалізує свої game rules;
- реалізує actions;
- може читати безпосередньо пов'язані Model;
- може викликати публічні game-logic methods інших Model;
- не змінює характеристики іншої Model прямим записом;
- описує або надає свої triggers;
- бере участь у DFS через спільну логіку базового класу;
- commit-ить свій persistent state.

Правило міжмодельної зміни: характеристика іншої Model не змінюється прямим присвоєнням. Потрібно викликати domain method самої цієї Model. Таким чином Model сама контролює інваріанти власного state.

Не вся залежність світу повинна виражатися через computed characteristics і triggers. Структурні зміни, для яких природно виконати явний перерахунок у момент конкретної події, можуть оброблятися прямо в `event_action()` / domain action.

Наприклад, складна графова властивість може зберігатися як пряма характеристика та централізовано перераховуватись відповідною моделлю при подіях, що можуть її змінити.

## 4. GameEvent

GameEvent — одна логічно миттєва зміна світу.

Одна ітерація Game Worker обробляє рівно одну GameEvent.

Кожна GameEvent має фіксований Game Time `Te`.

У межах однієї GameEvent:
- Game Time не змінюється;
- всі Model працюють з одним і тим самим `Te`;
- одна GameEvent може змінити багато Model;
- реальний час виконання PHP-коду не впливає на ігровий час;
- trigger-actions інших trigger-ів не виконуються каскадно в цій же GameEvent.

`event_action()` — кореневий game-logic method конкретної GameEvent. Після завершення `event_action()` game state цієї події вже вважається сформованим. Подальший DFS не є "стабілізацією світу"; він розповсюджує необхідність актуалізації на пов'язані Model.

## 5. EventContext

Кожна GameEvent має власний EventContext / UnitOfWork, який живе лише одну ітерацію worker-а. Окремий клас `IdentityMap` не потрібний: реєстр `(model_type, model_id) -> Model` належить самому `EventContext`.

Контекст щонайменше містить:
- `Te`;
- внутрішній реєстр моделей (функція IdentityMap);
- список initialized Model;
- список dirty / changed Model;
- службовий стан DFS;
- службові дані, потрібні для commit;
- ліміти/діагностику ланцюга Actions.

Реєстр контексту: `(model_type, model_id) -> один instance Model`.

`EventContext::get(type, id)` перевіряє реєстр, створює й реєструє новий instance перед викликом `Model::initialize()`. Саму ініціалізацію реалізує базовий `Model`. Поки вона не завершена, instance не можна використовувати як повноцінну Model. Одна й та сама Model у межах GameEvent ініціалізується лише один раз.

Стан EventContext не переноситься як mutable state між різними GameEvent довгоживучого worker-а.

### 5.1. Створення, видалення та публічний контракт

- Нові екземпляри створюються лише через `$context->create(ModelClass::class, $params)`; прямий виклик конструктора доменної Model не допускається. `EventContext` виділяє ID через persistence layer, реєструє instance, задає `T0 = Te` і викликає один раз `protected on_create(array $params): void`. `on_create()` визначає початкові direct/dynamic характеристики через звичайні setters; його аргументи не зобов'язані збігатися з характеристиками. Він може викликати інші доменні методи і створювати моделі, але не commit.
- Створення застосовує лише явно задекларовані defaults; відсутність обов'язкових значень — помилка. Новий instance доступний як готова Model тільки після успішного завершення `on_create()` і перевірки характеристик. Нова модель бере участь у DFS та trigger checks; для DFS її baseline означає «не існувала на початку події», а не дорівнює новій signature.
- `$context->delete($model)` виконує логічне видалення. Видалені екземпляри зберігаються лише для rewind, а у звичайній обробці повністю виключені з `get/find`, relationships, DFS і trigger checks. Залежності активних моделей, на які вплинуло видалення, інвалідуються інфраструктурою; доменна логіка видаленої моделі не виконується.
- Публічні методи: `get(class-string, int): Model` (exception, якщо немає), `find(class-string, int): ?Model`, `create(class-string, array): Model`, `delete(Model): void`, `gameTime(): int`. Доменні моделі не керують транзакцією або SQL безпосередньо. Помилки lifecycle, типів та характеристик переривають GameEvent з rollback.
- Точний lifecycle, `on_create()`, PHP-контракт, правила SQL-проєкцій та винятків наведено в [BASE_MODEL.md](BASE_MODEL.md); конкретне наповнення `relationships.yaml` буде визначено пізніше.

## 6. Типи характеристик

### 6.1. Пряма характеристика

Пряма характеристика — збережений game state, який не виводиться автоматично з інших характеристик.

Вона змінюється через game actions / domain methods.

### 6.2. Обчислювальна характеристика

Обчислювальна характеристика логічно визначається з інших характеристик та дозволених relationships.

В актуальній схемі всі обчислювальні характеристики зберігаються при `commit()`. Окремого типу "materialized computed" більше немає: materialization є стандартною властивістю всіх computed characteristics.

Окремо в описах Model позначаються **system-computed** характеристики (маркер `*`). Це не інший persistence type: system-computed, як і решта computed characteristics, зберігаються при `commit()`. Відмінність у способі отримання актуального значення: воно не обчислюється прямо в рамках game logic самої Model, а надається infrastructure за системними правилами. Типові приклади — reverse relationships та топологічні зв'язки карти.

System-computed relationship може безпосередньо надавати Model зв'язок з іншою Model, якщо цей зв'язок сам є природною характеристикою першої Model. Це не скасовує загального обмеження на довільний обхід `A -> B -> C` усередині звичайної computed logic.

Обчислювальна характеристика може використовувати:
- прямі характеристики своєї Model;
- dynamic characteristics своєї Model;
- інші computed characteristics своєї Model;
- характеристики безпосередньо пов'язаних Model.

Архітектурне обмеження: обчислювальна характеристика Model A не повинна переходити через relationship пов'язаної Model B до третьої Model C.

Дозволено: `A.computed -> B.characteristic`.

Не дозволено: `A.computed -> B.related_C -> C.characteristic`.

Якщо A потрібна інформація, що походить від C через B, B повинна надати відповідну власну computed characteristic, і A читає її з B.

Це правило потрібне для коректного propagation через graph relationships і `external_signature`.

Поки це розглядається як архітектурне правило. Жорсткий runtime-control через getter не є обов'язковим; його можна додати пізніше, якщо порушення правила стане практичною проблемою.

### 6.3. Динамічна характеристика

Dynamic characteristic актуалізується базовим Model один раз при ініціалізації: `X(Te) = X(T0) + saved_rate * (Te - T0)` (з урахуванням технічного масштабу). Кожна dynamic характеристика автоматично має computed `*_rate`, формула `compute_*_rate()`; rate зберігається при commit для наступного інтервалу. Окремо декларувати rate не потрібно. Advance не читає relationships. Глобальна швидкість Game Time не впливає на rate.

## 7. Межі dynamic characteristics

Загальний механізм не застосовує clamp чи корекцію на порогах. Поведінку на межах визначає доменна логіка конкретних тригерів на етапі їх реалізації.

## 8. Ініціалізація Model

При першому використанні Model в конкретній GameEvent:

1. Model завантажує persistent state.
2. Завантажуються збережені прямі, dynamic та computed characteristics попереднього commit.
3. Dynamic characteristics один раз доводяться від `T0` до `Te`, використовуючи тільки збережені власні характеристики.
4. До будь-яких змін, викликаних поточною GameEvent, Model фіксує локальний baseline, зокрема `initial_external_signature`.
5. Збережені computed values після initialization більше не вважаються автоматично актуальними для нового state `Te`; при потребі актуальне computed value перераховується за поточним state і дозволеними direct relationships.
6. Повторне temporal advance цієї Model у тій самій GameEvent не виконується.

Ключова вимога: baseline для поточної GameEvent повинен бути сформований до domain changes цієї GameEvent для даного instance.

## 9. Зв'язки між Model

Domain relationship — логічний зв'язок між Model, а не SQL foreign key.

Зв'язок може бути:
- двостороннім;
- одностороннім.

Напрямок означає, чи повинна зміна однієї Model розглядатися як потенційно значуща для іншої при propagation.

Domain relationship і фізичне представлення в SQL — різні рівні.

Тип relationship (прямий або system-computed) **не визначається** cardinality. Дозволені прямі та system-computed зв'язки як одиничні, так і колекційні. Прямий зв'язок зберігається у domain state; system-computed розв'язується інфраструктурою. Повні правила getter/setter та lazy loading — у [BASE_MODEL.md](BASE_MODEL.md).

## 10. Централізований опис relationships

Relationships не повинні бути розкидані по окремих реалізаціях DFS конкретних Model.

План:
- існує один централізований declaration/config relationships;
- він описує graph domain relationships;
- базовий `Model` має універсальний method, який за declaration повертає суміжні Model для поточного instance;
- `dfs()` реалізовано в базовому Model;
- конкретні Model не дублюють generic DFS logic.

Declaration може також містити persistence metadata:
- related model type;
- cardinality (single/collection);
- mode (direct/system-computed);
- direction;
- inverse relationship;
- JSON path typed reference;
- чи потрібна SQL FK projection;
- як отримати id для FK;
- junction mapping, якщо потрібно.

Кожен оголошений relationship має віртуальний accessor `<name>_id` для доступу до ID або ID[] без завантаження моделей. Приклади: `$army->player_id` та `$player->armies_id`. Єдиний суфікс `_id` використовується і для колекцій. Явно оголошені звичайні характеристики, що зберігають ID/ID[], не стають relationships лише через назву; їх getter має пріоритет, неоднозначні декларації заборонені.

Relationship getter повертає Model або `LazyCollection`. Кожна нова ітерація колекції отримує актуальний snapshot ID (у system-computed зокрема через SQL lookup), поточний `foreach` обходить фіксований snapshot; елементи ініціалізуються лише під час перебору. Нове звернення до `_id` повертає актуальний ID/ID[] без завантаження моделей. Для direct collection із уже актуальним state зайвий SQL не потрібний. System-computed зв'язки read-only; direct можна присвоювати як через об'єкт, так і через `_id`. Присвоєння direct collection (Model[] або ID[]) повністю замінює склад.

## 11. Зберігання state всередині Model

Доменний код звертається до характеристик як до властивостей (`$this->food`, `$this->army`, `$this->army_id`). Обов'язкові `__get()` / `__set()` делегують до контрольованих `getCharacteristic()` / `setCharacteristic()`. Явні методи — для інфраструктури. Генеруємо `@property` / `@property-read`; computed і computed-relation read-only; мутація списків через `[]` не підтримується.

Game characteristics зберігаються в контрольованому внутрішньому state, а не як довільні mutable PHP properties.

Для простих top-level values може використовуватись magic access, але реальна операція проходить через базову getter/setter infrastructure.

Це потрібно для:
- dirty tracking;
- validation;
- type handling;
- dynamic/computed lifecycle;
- централізованого контролю state mutations.

Технічні поля (`id`, context, caches, flags тощо) не є game characteristics і можуть бути звичайними PHP properties.

## 12. Вкладені структури characteristics

Для складних вкладених структур використовуються helper/wrapper classes.

У serialized state структура може містити службовий ключ `_class`.

Generic getter, побачивши `_class`, повертає відповідний wrapper, прив'язаний до parent Model і JSON path.

Wrapper:
- не є Model;
- не має власного lifecycle;
- не має окремого persistence;
- не має незалежної копії state;
- читає і змінює дані тільки через parent Model.

Назовні не видаються mutable array references, через які можна обійти контрольований Model state API.

Ключі з `_` зарезервовані для infrastructure metadata.

## 13. Typed references

Посилання на Model у JSON state повинно містити не лише id, а й model type.

Конкретний serialization format ще може бути обраний, наприклад:

`{"Castle": 12}`

або:

`{"model_type": "Castle", "id": 12}`

Мета — generic loader повинен однозначно знати, Model якого класу завантажувати.

## 14. Persistence у SQL

Авторитетна SQL-схема: [WORKER_EVENTS_PERSISTENCE.md](WORKER_EVENTS_PERSISTENCE.md). Окрема таблиця екземплярів кожного типу містить ID, lifecycle, current_state_id та SQL-проєкції. Єдина таблиця `model_states` містить повні незмінні JSONB-знімки direct, dynamic, computed, trigger_states. Проєкції не є джерелом game state: setter позначає їх dirty, flush відбувається перед залежним SQL lookup або commit.

## 15. Commit

Після DFS та trigger checks кожна ініціалізована модель отримує один повний snapshot, навіть без зміни характеристик; `current_state_id` оновлюється атомарно. Computed values і rates перераховуються, temporal anchor = Te. Для видалених моделей зберігається останній доступний стан та lifecycle без виклику формул після видалення. Історія обов'язкова, без автоматичного очищення. SQL-транзакція охоплює всі зміни GameEvent, проєкції, черги та event_log.

## 16. `external_signature`

`external_signature` — semantic representation тільки тієї частини Model state, зміна якої може змінити computed characteristics інших безпосередньо пов'язаних Model.

У `external_signature` не входить автоматично:
- весь state Model;
- все, що інша Model може коли-небудь прочитати в action;
- всі характеристики, цікаві frontend.

Критерій включення:

якщо інша Model використовує характеристику M у своїй computed characteristic, зміна цієї характеристики повинна відобразитися в `M.external_signature`.

Signature може складатися як із raw values, так і з semantic aggregates.

Якщо до `external_signature` входить характеристика-зв'язок, вона представлена **ID пов'язаної моделі** (для колекції — ID[]), а не `external_signature` пов'язаних моделей. Зміна складу зв'язку відображається через ID; зміни стану пов'язаних моделей поширюються окремо через DFS.

`external_signature` не зберігається в БД окремим persisted hash.

Для кожного instance під час initialization фіксується `initial_external_signature`.

Пізніше DFS порівнює його з поточним `external_signature`.

## 17. DFS

Після `event_action()` worker робить snapshot Model, які вже initialized на цей момент.

Це фіксований список roots. Model, які будуть initialized вже під час DFS, до root snapshot не додаються.

Worker:

```text
roots = snapshot(initialized_models)
for M in roots:
    M.dfs()
```

`dfs()` реалізований у базовому Model.

Перед зміною прямої характеристики-зв'язку універсальний setter перевіряє централізовану декларацію напрямків DFS та накопичує **втрачені DFS-ребра** в `previous_dfs_edges` самої моделі. Зберігаються тільки DFS-значущі ребра. Список — тимчасовий технічний стан моделі на одну GameEvent, не persisted characteristic. Повторні зміни накопичують ребра з дедуплікацією; повернення початкового значення не очищує список. Зворотні system-computed колекції змінюються через setter прямого зв'язку і окремого відстеження не потребують.

При DFS модель бере **об'єднання `previous_dfs_edges` та актуальних DFS-ребер**, визначених за поточними зв'язками і централізованою декларацією. EventContext керує обходом та ініціалізацією, але не зберігає й не визначає ребра. Наявність старого ребра не означає безумовного propagation: перехід до сусідів відбувається лише якщо `external_signature` моделі відрізняється від `initial_external_signature`.

Алгоритм:

```text
dfs(M):
    if M.dfs_visited:
        return

    M.dfs_visited = true

    if M.external_signature == M.initial_external_signature:
        return

    for U in union(M.previous_dfs_edges, current_dfs_neighbors(M)):
        initialize(U) if needed
        U.dfs()
```

`dfs_visited` — окремий event-local flag.

IdentityMap відповідає за single initialization, а `dfs_visited` — за graph traversal. Це різні задачі.

DFS може ініціалізувати додаткові Model. Їх dynamic state доводиться до того ж `Te`.

DFS не виконує trigger actions і не є другою фазою domain stabilization.

## 18. Пряма domain logic замість DFS/computed, коли це природно

Не всі залежності повинні автоматично "випливати" з graph cascade.

Якщо зміна має складну структурну семантику, її можна явно обробити в domain action.

Типова схема:

```text
Model A змінила структурний state
-> викликає domain method Model B
-> Model B перераховує/оновлює свої прямі характеристики
-> ці зміни далі вже видимі через звичайний external_signature/DFS
```

Особливо це корисно для graph/connectivity calculations, масового оновлення набору пов'язаних сутностей і state, який простіше і надійніше зберігати явно, ніж рекурсивно виводити з computed chain.

## 19. Worker: одна ітерація

Актуальний pipeline:

1. Вибрати наступну GameEvent.
2. Зафіксувати її `Te`.
3. Створити EventContext із внутрішнім реєстром моделей і відкрити SQL-транзакцію.
4. Ініціалізувати root Model на `Te`.
5. Виконати відповідний `event_action()`.
6. Зробити snapshot поточного `initialized_models`.
7. Для кожної Model зі snapshot викликати `dfs()`.
8. Після DFS взяти новий повний `initialized_models`.
9. Для кожної initialized Model перевірити її triggers і створити/оновити потрібні scheduled trigger checks.
10. Виконати commit.
11. Завершити GameEvent.

Якщо під час trigger check ліниво ініціалізується додаткова Model лише для читання, вона також повинна отримати trigger check у цій фазі. Сам факт read-only initialization не запускає новий DFS.

Worker не містить game business logic. Він лише вибирає подію, задає `Te`, створює context, завантажує root Model, викликає один entry point, запускає generic post-action pipeline і commit-ить результат.

## 20. Детермінований порядок GameEvent

Worker обирає готові події за `scheduled_time ASC`, потім trigger перед user_action, потім ID ASC. Te = scheduled_time; прострочені тригери не зсуваються. Перед вибором worker присвоює поточний Game Time всім ще не запланованим user actions. Наступна подія на тому самому Te бачить committed result попередньої. Деталі — у [WORKER_EVENTS_PERSISTENCE.md](WORKER_EVENTS_PERSISTENCE.md).

## 21. Actions і naming methods

Action — логічно значущий domain method, який може змінити game state.

Не кожен private/helper setter є окремою Action.

Поточні prefixes:

### `api_{name}()`

Безпосередня точка входу з API.

Не кожен `api_*` зобов'язаний бути GameEvent: чисто описові зміни, які не впливають на gameplay, можуть оброблятися синхронно.

### `user_{name}()`

Gameplay action користувача, що виконується через worker як GameEvent.

Колишній окремий prefix `async_user_*` не використовується.

### `check_trigger_{name}()`

Перевірка та прогноз trigger-а. Не змінює game state. Для state trigger infrastructure окремо використовує technical previous boolean state, щоб визначити факт переходу; це не змінює return format `check_trigger_*()`. Для event trigger previous boolean state не використовується.

### `on_trigger_{name}()`

Game action при фактичному спрацюванні trigger-а. Виконується лише в окремій GameEvent trigger-а.

Міжмодельні game methods окремого обов'язкового prefix не мають.

## 22. Trigger: призначення

Trigger — не synonym для "якщо умова true, встановити flag".

Головні задачі trigger engine:
- прогнозувати важливу часову межу;
- не дозволити dynamic calculation перескочити цю межу;
- створити окрему GameEvent точно у прогнозований момент;
- за потреби виконати domain action в окремій GameEvent.

Актуальний game state визначається characteristics/domain logic, а не stored flags, які trigger вручну перемикає.

## 23. Види trigger

Підтримуються два види: `[state trigger]` і `[event trigger]`.

### Декларація тригерів Model

Конкретна модель оголошує тригери через `protected static function triggers(): array`. Ключ — назва, значення — **тільки** `'event'` або `'state'`:

```php
protected static function triggers(): array
{
    return [
        'completed' => 'event',
        'food_empty' => 'state',
    ];
}
```

Для кожного імені `{name}` обов'язкові `check_trigger_{name}()` і `on_trigger_{name}()`. Для типу `state` додатково обов'язковий `state_trigger_{name}(): bool` — поточна boolean-умова. Тип `event` такого методу не потребує. Базовий `Model::check_all_triggers()` перебирає декларацію; trigger engine відповідає за прогнозування, попередній стан state trigger, чергу та виконання.

У декларації немає додаткових полів, пріоритетів чи спеціальних progress-типів. Спільну перевірку прогресу можна реалізувати `protected` helper-ом базового `Model`, який викликається з індивідуального `check_trigger_{name}()`. Один `state` trigger — одна boolean-умова; для незалежних ресурсів/станів використовуються окремі тригери.

### 23.1. `[state trigger]`

State trigger прив'язаний до boolean-умови та відстежує зміну її стану. Trigger engine пам'ятає попередній boolean state і реагує на обидва переходи:

- `false -> true`;
- `true -> false`.

Одна й та сама умова може переходити між станами багато разів, тому state trigger може спрацьовувати багаторазово. Для обох напрямків використовується один `on_trigger_{name}()`; якщо domain behavior залежить від напрямку переходу, method визначає актуальний state/transition.

Technical previous-state state trigger-а зберігається infrastructure у `model_states.trigger_states` і не є domain characteristic Model. Під час створення моделі інфраструктура запам'ятовує результат `state_trigger_{name}()` як початковий стан **без спрацювання**; далі обробляє тільки фактичні переходи.

Типові приклади — `empty_food`, `empty_coins`, досягнення/вихід зі storage capacity та інші boolean boundaries, де важливі обидві зміни стану.

### 23.2. `[event trigger]`

Event trigger представляє окреме настання події або часової межі. Для нього previous boolean state не використовується: кожне нове настання умови є окремою подією і може породити окрему trigger GameEvent.

Event trigger також може спрацьовувати багаторазово, якщо відповідна подія може наставати повторно. Після одного спрацювання наступне настання прогнозується та обробляється незалежно.

Типові приклади — досягнення наступної Region, завершення поточного recruit, завершення BuildingUpgrade або іншого процесу.

## 24. Семантика `check_trigger_*()`

`check_trigger_*()` не виконує Action.

Він повертає прогноз:
- `false` — trigger не прогнозується;
- `N > 0` — trigger очікується через `N` одиниць Game Time;
- `N = 0` — trigger уже повинен бути перевірений/спрацьовувати на поточному `Te`.

`N` — відносний час від поточного `Te`. Return format однаковий для обох видів trigger. Для `[state trigger]` engine додатково порівнює актуальний boolean state з infrastructure previous-state і створює trigger GameEvent тільки для фактичного переходу. Для `[event trigger]` previous-state не перевіряється: `N = 0` означає окреме актуальне настання події.

Навіть `N = 0` не запускає `on_trigger_*()` у поточній GameEvent.

Замість цього створюється scheduled trigger check на той самий `Te`, який буде окремою наступною ітерацією worker-а.

## 25. Scheduled trigger check

Scheduled record означає: у заданий Game Time створити GameEvent і повторно перевірити trigger.

Він не означає безумовне виконання trigger action.

При зміні прогнозу попередній scheduled check логічно скасовується, новий створюється окремим записом. Перед виконанням handler-а актуальність завжди перевіряється повторно.

Усі trigger-и працюють однаково; архітектура не фіксує поділу на "активні" й "пасивні". Ці назви можуть використовуватися лише як умовна класифікація під час обговорення.

## 26. Trigger action як окрема GameEvent

Схема:

1. GameEvent A змінює світ.
2. Після DFS `check_trigger_X()` повертає `0`.
3. Створюється scheduled trigger check X на `Te`.
4. GameEvent A commit-иться.
5. Worker окремою наступною ітерацією бере X.
6. Model ініціалізується на тому ж `Te`.
7. Trigger повторно перевіряється.
8. Якщо trigger актуальний — виконується `on_trigger_X()`.
9. Далі ця GameEvent проходить звичайний pipeline DFS -> trigger checks -> commit.

Це прибирає необхідність другого trigger cascade в одній worker iteration і значно зменшує залежність результату від порядку одночасно готових trigger-actions.

## 27. Довготривалі процеси

Часові межі довготривалих процесів задаються через trigger-механізм.

Типовий патерн:
- dynamic `remaining_time` у мілісекундах Game Time;
- computed `remaining_time_rate`: логічно -1 під час роботи, 0 під час паузи;
- trigger на boundary/completion;
- scheduled trigger check у прогнозований момент.

Scheduled record є лише інфраструктурним способом повернутися до перевірки trigger-а в потрібний Game Time. Перед виконанням будь-якої trigger action умова завжди перевіряється повторно.

## 28. Cycle protection

DFS не зациклюється завдяки `dfs_visited`.

Triggers не виконують cascade-actions у межах тієї ж GameEvent.

Основний ризик рекурсивного циклу лишається в domain Actions:

`A.action() -> B.action() -> A.action() -> ...`

EventContext повинен мати аварійний guard:
- max action calls per GameEvent;
- за потреби max nested depth;
- diagnostic call chain.

При перевищенні guard GameEvent повинна бути aborted без partial commit, а diagnostic information — записана.

## 29. Game Time

Один tick = 1 мс ігрового часу. `game_time = sync_game_time + round((real_time_ms - sync_real_time) * speed / 10)`. Speed 10 = 1:1. Paused зупиняє час і worker processing; speed 0 без paused дозволяє обробку готових подій. Te незмінний у GameEvent. Після простою адміністратор вручну визначає опорну точку перед запуском worker-а; автоматичної компенсації немає. Деталі game_clock і точності — у [WORKER_EVENTS_PERSISTENCE.md](WORKER_EVENTS_PERSISTENCE.md).

## 30. Історія станів

Повна історія model_states, event_log та lifecycle моделей і тригерів обов'язкова в MVP. Snapshot для кожної ініціалізованої моделі в кожній успішній GameEvent, без автоматичного очищення. Порядок визначається event_id, не лише game_time.

## 31. Debug rewind

Реалізація rewind, API та тестування — після реалізації MVP, не обов'язково наступна версія. SQL-структура та повна історія мають підтримувати майбутнє відновлення. Лінійна історія без гілок; майбутні події при rewind видаляються, user actions не replay-яться. Проєкт алгоритму — у [WORKER_EVENTS_PERSISTENCE.md](WORKER_EVENTS_PERSISTENCE.md).

## 32. Replay і randomness

Для точного debugging/replay випадкові результати повинні бути відтворюваними.

Для GameEvent, де використовується randomness, треба зберігати достатній deterministic context, наприклад RNG seed/state або фактично використані random values.

При однаковому вході й однаковому RNG context replay повинен давати той самий game result.

## 33. Persistence consistency і transaction

Неочікувана помилка або guard failure: rollback усієї GameEvent, діагностика та зупинка worker-а. Подія залишається невиконаною. Очікуване доменне відхилення user action не зберігає доменних змін, але атомарно фіксує результат і причину; worker продовжує роботу.

## 34. User actions і черга worker

API приймає player_id, model, instance_id, method, args, перевіряє формат, реєструє user_actions і повертає action_id. Авторизація користувачів не входить до MVP; player_id передається у запиті. Worker перевіряє ігрові права та допустимість дії на Te. Статуси pending/executed/rejected, причина відхилення зберігається. API не виконує gameplay domain logic. Контракт SQL та черг — у [WORKER_EVENTS_PERSISTENCE.md](WORKER_EVENTS_PERSISTENCE.md).

## 35. Realtime / API — тільки архітектурна межа

Моделі не повинні знати:
- хто зараз підключений;
- що відкрито у frontend;
- як виглядає transport message;
- як працює WebSocket/HTTP layer.

Gameplay state змінюється в domain layer, а зовнішня доставка state — окрема infrastructure responsibility.

Конкретний frontend protocol, subscriptions, frontend representation і UI в цьому документі не визначаються.

## 36. Конфігурація game parameters

Числові gameplay constants та функції балансу не повинні бути hardcoded у domain methods.

Вони зберігаються в окремих JSON configurations:
- starting parameters;
- global game/balance parameters.

Для level/distance-dependent values використовується декларативний rule format: table / function / piecewise ranges.

Domain code читає параметри конфігурації, але сама структура event processing, relationships, triggers, Game Time та persistence не залежить від конкретних балансних чисел.

## 37. Підсумковий pipeline

```text
Worker:
    event = get_next_event()
    Te = event.game_time

    context = new EventContext(Te)
    context.begin_transaction()

    root = context.get(event.model, event.instance_id)
    root.event_action(event.payload)

    roots = snapshot(context.initialized_models)

    for M in roots:
        M.dfs()

    checked = set()
    while exists initialized Model not in checked:
        M = next_unchecked_initialized_model()
        M.check_all_triggers()
        checked.add(M)

    context.commit()
```

Initialization:

```text
load persisted state
advance dynamic characteristics to Te
    using only own saved direct/computed values
capture initial_external_signature
switch computed getters to live recalculation (no cache)
```

DFS:

```text
if dfs_visited:
    return
dfs_visited = true

if external_signature == initial_external_signature:
    return

for related_model in union(previous_dfs_edges, current_dfs_neighbors(this)):
    initialize related_model if needed
    related_model.dfs()
```

Trigger check:

```text
false         -> no predicted event
N > 0         -> schedule check at Te + N
N = 0         -> schedule separate check GameEvent at Te
```

Commit:

```text
persist direct state
persist dynamic state
recompute + persist computed state
flush remaining dirty relationship projections
persist trigger-check/GameEvent changes
write mandatory full model_states snapshot for every initialized Model
commit atomically
```

## 38. Ключові інваріанти

1. Одна worker iteration = одна GameEvent.
2. Всі Model однієї GameEvent використовують один `Te`.
3. Model temporal state advance виконується максимум один раз за GameEvent.
4. Dynamic characteristic не читає relationships.
5. Computed characteristic не виконує **явного** переходу через другий relationship (`$this->relation->other_relation->value`). Очікуваний механізм отримання такого результату — `$this->relation->computed_value`: пов'язана Model сама обчислює свої подальші залежності; транзитивні залежності через computed characteristics дозволені.
6. Всі computed characteristics зберігаються при commit.
7. Характеристики Model змінюються тільки methods самої Model.
8. `external_signature` містить тільки міжмодельні computed dependencies.
9. `initialized` і `dfs_visited` — різні стани.
10. DFS не виконує trigger actions.
11. Trigger action завжди є окремою GameEvent.
12. `check_trigger() == 0` означає окрему GameEvent на тому самому `Te`.
13. Worker не містить game business logic.
14. SQL FK/junction — projection domain relationships, а не друге джерело game state; direct relationship setters оновлюють їх одразу в транзакції.
15. GameEvent повинна commit-итися атомарно або не commit-итися взагалі.
16. Складні структурні залежності дозволено явно оновлювати через domain actions, а не насильно виражати через computed/trigger cascade.
17. Relationship mode (direct/system-computed) не залежить від cardinality; system-computed read-only.
18. Віртуальний `_id` повертає ID або ID[] без завантаження моделей, а getter звичайних ID characteristics має пріоритет.
19. Lazy collection не кешує склад між ітераціями; кожний `foreach` фіксує власний актуальний snapshot ID.
20. EventContext володіє внутрішнім IdentityMap-реєстром; `Model` реалізує ініціалізацію.


## 39. Інтеграційні сценарії та критерії готовності MVP infrastructure

Тести використовують спеціальні тестові моделі незалежно від доменної логіки гри, з реальною PostgreSQL persistence та контрольованим Game Time. Мінімальні сценарії:

- Identity map, lazy initialization, створення/видалення, rollback lifecycle; magic properties та read-only/unknown field errors.
- Direct/computed relationships, `_id` без ініціалізації, актуальні колекції, flush-before-query і rollback projections.
- Лінійний advance з попереднім rate, незмінний Te, rate після commit, pause/resume процесу та глобальний speed.
- DFS по зміненій signature, втрачені edges, цикли, нові моделі; перевірка тригерів усіх initialized моделей.
- State trigger initial true без handler-а, обидва переходи, скасування/заміна прогнозу, повторна перевірка, event trigger і окрема GameEvent на тому самому Te.
- Дві черги, прострочені події, tie-break trigger before user_action, призначення scheduled_time, paused та speed 0.
- Повні snapshots навіть для незмінених initialized моделей, trigger_states, current_state_id, event_log та soft deletion.
- API enqueue, action_id, pending/executed/rejected, перевірка прав і відхилення без domain changes.
- Ін'єкція помилки в action/DFS/trigger check/commit: відсутність partial writes, джерело pending, worker stopped; повторний запуск без дублювання committed events.

Готовність: усі сценарії проходять автоматизовано, міграції працюють на чистій БД, worker запускається і зупиняється контрольовано, помилки діагностуються, SQL та in-memory state узгоджені. Rewind не є критерієм готовності MVP. Конкретні тестові fixtures і реалізація — завдання Codex.
