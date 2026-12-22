Ты работаешь в корне репозитория ~/work/zeroSuite.

Реализуй в zeroSuite новый read-only Domain Knowledge layer на основе книг, которые уже
лежат в каталоге knowledge/. Нужна не распаковка книг в контекст агента и не общий RAG,
а небольшая проверенная база операционных карточек с детерминированным поиском и
интеграцией в существующий research workflow.

Не ограничивайся планом или архитектурным описанием: после изучения репозитория реализуй
функциональность, наполни начальный набор карточек, добавь проверки, обнови реально
используемые инструкции и документацию и выполни smoke/regression checks.

════════════════════════════════════════
1. СНАЧАЛА ИЗУЧИ СУЩЕСТВУЮЩУЮ АРХИТЕКТУРУ
════════════════════════════════════════

Прочти как минимум:

- AGENTS.md;
- ARCHITECTURE.md;
- RESEARCH_WORKFLOW.md;
- БАЗА.md;
- README.md;
- package.json;
- opencode.jsonc;
- packages/contracts;
- packages/launcher;
- packages/research;
- packages/static-adapter;
- packages/semantic-adapter;
- packages/exploitation;
- packages/store;
- scripts/check-contracts.mjs;
- scripts/check-portability.mjs;
- scripts/release-security-check.mjs;
- scripts/release-doctor.mjs.

При необходимости изучи соседние packages и scripts, чтобы понять:
- как регистрируются доменные typed tools;
- какие tools доступны research и research-auto;
- как формируются AGENTS.md и system instructions;
- какие файлы являются source of truth, а какие — generated/legacy copies;
- как устроены schemas, validators, smoke tests, packaging и release checks.

Следуй существующим архитектурным и стилевым соглашениям. Не создавай параллельный
фреймворк и не дублируй уже существующую функциональность.

AGENTS_.md и другие похожие файлы не считай автоматически актуальными: сначала определи,
используются ли они runtime. Не правь только generated copy, если существует базовый
источник инструкций.

════════════════════════════════════════
2. ЧТО ДОЛЖНО ПОЛУЧИТЬСЯ
════════════════════════════════════════

Должны появиться четыре разделённых слоя:

1. knowledge/sources/
   Исходные PDF/EPUB, read-only. Они нужны для provenance и ручной сверки, а не для
   постоянной загрузки агентом.

2. knowledge/packs/
   Небольшие содержательные Markdown-карточки с машинно-читаемыми метаданными.

3. Детерминированный knowledge index и read-only retrieval.
   Поиск по метаданным, ключевым словам, стадии workflow и признакам target.
   Без embeddings и без использования target Semantic Search.

4. Короткое правило маршрутизации в реально используемых AGENTS/system instructions.
   Агент должен выбирать несколько релевантных карточек по свежим observations,
   а не читать книги целиком.

Knowledge layer НЕ является:
- prior-research;
- источником candidates сам по себе;
- evidence текущего target;
- заменой Exploit KB из exploitDev/exploit-development;
- заменой Ghidra/REA, dependency analysis или target Semantic Search;
- новым способом выставлять verdicts.

════════════════════════════════════════
3. ОРГАНИЗАЦИЯ КНИГ И ИСХОДНИКОВ
════════════════════════════════════════

Сейчас книги лежат непосредственно в knowledge/. Аккуратно перемести их в:

knowledge/sources/

Не изменяй содержимое PDF/EPUB. Сохрани исходные файлы и вычисли SHA-256.

Создай knowledge/sources/manifest.json или эквивалент в принятом в репозитории формате.
Для каждого источника укажи:
- source_id;
- нормализованное название;
- авторов, если они достоверно видны в книге;
- издание/год, если достоверно установлены;
- локальный относительный путь;
- SHA-256;
- размер;
- формат;
- статус извлечения текста;
- ограничения обработки.

Не выдумывай отсутствующие bibliographic fields. Не скачивай дополнительные книги.

Для PDF/EPUB используй доступные локальные средства извлечения текста. 

Исходные книги не должны попадать в публичные release archives или dist по умолчанию. Добавь необходимые packaging/release exclusions и проверку, что PDF/EPUB и временные text extraction files не упаковываются. Сами самостоятельно написанные карточки и index
могут распространяться без исходных книг.

Knowledge cards не должны требовать обязательного наличия PDF/EPUB для работы retrieval.
Если источник локально отсутствует, карточка и её provenance остаются доступными, а
source_available может быть false.

════════════════════════════════════════
4. ФОРМАТ КАРТОЧЕК
════════════════════════════════════════

Используй Markdown с машинно-читаемыми метаданными и JSON Schema в существующем стиле
репозитория. Предусмотри как минимум следующие поля:

- id — стабильный уникальный идентификатор;
- title;
- kind;
- pack;
- summary;
- applies_when;
- use_for;
- architectures;
- runtimes;
- protocols;
- frameworks;
- bug_classes;
- keywords;
- version_sensitivity;
- evidence_authority — всегда false;
- provenance — source_id, chapter/section, pages или другие доступные locators;
- review_status.

Поддержи осмысленные kind, например:
- analysis_pattern;
- investigation_playbook;
- tool_playbook;
- protocol_profile;
- framework_profile;
- environment_recipe;
- case_study;
- fuzzing_pattern.

Не делай отдельную карточку на каждую главу. Одна карточка должна решать конкретную
исследовательскую задачу.

Тело карточки, где применимо, должно содержать:

- When to use / Когда применять;
- Procedure / Порядок исследования;
- Semantic queries;
- Ghidra/REA checks;
- Dependency checks;
- Runtime/fuzzing hints;
- Common false positives;
- Limitations;
- Provenance.

Основной текст карточек пиши на русском, сохраняя английские технические термины.
Semantic queries давай на английском, чтобы их можно было непосредственно использовать
для поиска функций по декомпилированному коду.

Каждая карточка должна помогать выполнить действие: сформировать запрос, выбрать трассу,
проверить guard, подготовить seed/oracle или восстановить окружение. Не создавай карточки,
которые являются только кратким пересказом главы.

Все версии, offsets, commands и конкретные уязвимости из case studies помечай как
version-sensitive. Не превращай их в универсальные правила.

════════════════════════════════════════
5. НАЧАЛЬНОЕ НАПОЛНЕНИЕ
════════════════════════════════════════

Создай стартовый набор примерно 25–40 качественных карточек. Лучше меньше, но полезнее;
не добавляй карточки ради количества.

Приоритеты:

A. Practical Binary Analysis:
- ограничения disassembly;
- backward slicing;
- taint analysis;
- binary instrumentation;
- symbolic execution и path explosion;
- выбор static/dynamic observation.

B. The Art of Software Security Assessment:
- candidate-point audit;
- tracing direction;
- allocation/copy size mismatch;
- integer conversion и signedness;
- variable relationships;
- cleanup/error paths;
- IPC, synchronization и state;
- превращение source-level audit вопроса в binary evidence request.

C. Practical Reverse Engineering:
- function invocation и ABI reconstruction;
- восстановление stack frame;
- распознавание compiler constructs;
- ARM/Thumb;
- obfuscation/anti-RE как отдельный blocker.

D. The Ghidra Book:
- уточнение types и xrefs;
- ограничения decompiler output;
- headless/PyGhidra analysis;
- BSim/version comparison;
- bounded code/ir evidence extraction.

E. Attacking Network Protocols:
- protocol reconstruction;
- framing/transport/application separation;
- parser differentials;
- stateful protocol investigation;
- protocol-aware seeds and oracles.

F. A Bug Hunter’s Diary, The Shellcoder’s Handbook, Hacking: The Art of Exploitation,
  The Antivirus Hacker’s Handbook:
- только обобщаемые investigation/case-study/primitive/fuzzing patterns;
- не копируй устаревшие allocator internals и version-specific exploit steps как актуальные;
- не дублируй существующие primitive/architecture/runtime references из exploitDev.

G. The Spacecraft Hacker’s Handbook:
- space-system program model;
- CCSDS/PUS/TM/TC/SLE orientation;
- F′/cFS framework profiles;
- flight-software telecommand investigation;
- SATCOM firmware analysis;
- изолированные environment recipes;
- протокольные semantic queries и fuzzing hints.

Для каждой карточки проверь происхождение по книге. Не пиши уверенные страницы или главы,
которые не были найдены в исходнике.

════════════════════════════════════════
6. INDEX И RETRIEVAL
════════════════════════════════════════

Сделай index производным от карточек, а не вторым вручную поддерживаемым источником
истины. Добавь deterministic build/validate command.

Index должен позволять искать по:
- свободному query;
- kind/pack;
- workflow stage;
- architecture;
- runtime;
- protocol;
- framework;
- bug class.

Добавь read-only typed tools в существующем стиле zeroSuite. Предпочтительный интерфейс:

- knowledge_search:
  вход — query и необязательные filters;
  limit по умолчанию 5, разумный жёсткий максимум;
  выход — card IDs, titles, краткие summaries, match reasons и retrieval score.

- knowledge_get:
  вход — card ID;
  выход — содержимое одной карточки и provenance.

- knowledge_status:
  выход — количество cards/packs, index validity и доступность источников.

Если в репозитории приняты другие naming conventions, используй их, но сохрани эту
функциональность.

Retrieval score — только relevance для поиска, не confidence и не вероятность уязвимости.

Требования:
- никаких embeddings;
- никаких сетевых вызовов;
- никакого target Semantic Search;
- никакого arbitrary file read;
- knowledge_get принимает только известный card ID, а не произвольный путь;
- path containment и schema validation;
- никаких записей в knowledge во время research case;
- никакой автоматической загрузки всех карточек в контекст;
- tools доступны в research и research-auto в соответствии с существующими permissions.

Не создавай candidates и не изменяй case evidence при одном лишь knowledge_search.

════════════════════════════════════════
7. ИНТЕГРАЦИЯ С RESEARCH WORKFLOW
════════════════════════════════════════

Обнови реально используемые AGENTS/system instructions и БАЗА.md/RESEARCH_WORKFLOW.md.

Правило для агента должно требовать:

1. На этапах program/threat model, runtime reconstruction, Ghidra/Semantic/dependencies,
   static investigation и fuzzing сначала проверить, есть ли применимые knowledge cards.

2. Выбирать карточки только по свежим observations текущего target:
   architecture, runtime, protocol, framework, input format и dependency evidence.

3. Загружать обычно не более 3–5 карточек за исследовательский шаг.

4. Использовать их для:
   - уточнения program/threat model;
   - semantic query generation;
   - выбора Ghidra/REA checks;
   - dependency/reachability вопросов;
   - runtime recipes;
   - fuzz seeds, dictionaries и oracles.

5. Не использовать Domain Knowledge как evidence текущего target и не повышать verdict.

6. Не импортировать книги в prior-research.

7. Не изменять knowledge pack во время case. Предложения по улучшению карточек оставлять
   отдельно для последующего review.

8. Не обращаться к полным книгам при обычной работе. Provenance используется для проверки
   карточки, а не для чтения сотен страниц агентом.

9. Не подменять или дублировать Exploit KB. Для demonstrated primitive и bounded exploit
   experiment продолжать действуют существующие exploitation gates.

Обнови готовые этапные промпты в БАЗА.md ненавязчиво: knowledge lookup является
дополнительным read-only шагом, а не обязательной линейной стадией и не поводом начать
исследование заново.

════════════════════════════════════════
8. VALIDATION И TESTS
════════════════════════════════════════

Добавь проверки, соответствующие существующей структуре репозитория:

- schema validation карточек;
- duplicate card IDs;
- broken source references;
- missing provenance;
- evidence_authority != false;
- index/card mismatch;
- path traversal и arbitrary card path rejection;
- search limit enforcement;
- deterministic search results;
- knowledge_get для существующего и неизвестного ID;
- корректная работа при отсутствующем PDF/EPUB;
- отсутствие writes в knowledge при research operations;
- отсутствие книг и extraction artifacts в release archive;
- smoke test knowledge tools в research permissions.

Добавь отдельный knowledge doctor/smoke script и подключи его к существующим contract или
release checks там, где это архитектурно уместно. Не ломай существующие entrypoints.

Проверь как минимум такие retrieval scenarios:
- запрос про CCSDS/cFS telecommand находит space-domain cards;
- запрос про taint/backward slicing находит binary-analysis cards;
- запрос про protocol reconstruction находит protocol cards;
- запрос про allocation/copy mismatch находит audit cards;
- результаты не содержат verdict или claim об уязвимости текущего target.

Запусти новые проверки и существующие релевантные regression checks, включая contracts,
portability и release security. Не изменяй старые тесты ради скрытия ошибок. Если полный
набор невозможно выполнить, перечисли что именно не запущено и почему.

Не запускай target binaries, PoC, fuzzers, debugger или emulator на host. Для реализации
knowledge layer это вообще не требуется.

════════════════════════════════════════
9. КРИТЕРИИ ПРИЁМКИ
════════════════════════════════════════

Работа считается завершённой только если:

- книги сохранены без изменения содержимого и учтены в manifest;
- создан начальный проверенный набор карточек;
- schemas/index/validators работают;
- knowledge_search/get/status доступны агенту как read-only typed tools;
- retrieval не требует GPU, embeddings или target Semantic Search;
- реально используемые AGENTS/system instructions содержат маршрутизацию;
- БАЗА.md и RESEARCH_WORKFLOW.md отражают новый слой;
- books не попадают в release/dist;
- отсутствие books не ломает cards/retrieval;
- verdict/evidence/exploitation gates не ослаблены;
- smoke и релевантные regression checks выполнены;
- в финальном отчёте перечислены изменённые компоненты, команды проверки, результаты,
  оставшиеся ограничения и книги, которые не удалось полноценно обработать.

Не заканчивай работу одним списком предложений или пустыми шаблонами. Нужна работающая
реализация и содержательное начальное наполнение.