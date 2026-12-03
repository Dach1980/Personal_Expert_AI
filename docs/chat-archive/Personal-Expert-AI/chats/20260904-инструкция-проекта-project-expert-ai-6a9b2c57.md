# Инструкция проекта Project Expert AI

Conversation ID: `6a9b2c57-afdc-83eb-a2f5-feef32340758`  
Project ID: `g-p-6a961f5042c88191b0e3d0ad96b0530a`  
Date (UTC): 2026-09-04 20:38

Это человекочитаемый архив беседы; её ID и время создания зафиксированы в `../manifest.json`.

---

## Пользователь

Подговь подробную инструкцию: как мы создали наш проект Project Expert AI, какая структура проекта, как реализован emmbending и rag. Нужно чтобы мне и тебе было понятно, как всё работает, и присвоим ей версию после того как мы её подробно проанализируем и оставим всё нужное.
далее этую инструкцию предлагаю включить в отдельную папку на github, чтобы в любой момент ты и я могли вспомнить реализацию. в конце инструкции предлагаю дописать, что мы планируем сделать для следующего улучшения, что это выделить в отдельную папку на github "улучшения (переведи на английский)" - им тоже присвоить версии, чтобы ты мог туда записывать, какие ошибки или полезные вещи из других проектов (таких как gramax) мы должны реализовать следующими шагами.
ещё в качестве одно улучшения я предлаю в проекте сделать отдельную админовскую страницу, где мы будем работать на обучением модели, будем продумывать тесты (тоже создать отдельную папку на github) - что модель должна проверить в документации (наш skill), какие ответы должна получить (наш reference), и что в итоге получает - делаем таблицу сравнения с логами, результаты тоже надо записывать на github для дальнейшего анализа

---

## Ассистент

Да. Я предлагаю сделать это не просто «инструкцией», а **живой технической документацией проекта**, которая станет для нас своего рода `source of truth`: по ней через несколько месяцев мы сможем восстановить, **что именно сделали, почему сделали именно так и как устроен текущий RAG-конвейер**.

И я бы разделил документацию на три уровня:

1. **`docs/architecture/` — как система устроена сейчас.**
2. **`docs/improvements/` — что мы хотим изменить и что узнали из других проектов, например Gramax.**
3. **`tests/` — как мы проверяем качество Expert AI и что считаем правильным ответом.**

При этом слово **«улучшения»** я предлагаю переводить как **`improvements`**. Это наиболее естественное название для GitHub-папки.

### Важный момент

Я сейчас не буду сразу записывать документ в GitHub как окончательную версию. Сначала предлагаю **подробно разобрать текущую реализацию**, сверить её с фактическим кодом и нашими предыдущими решениями, а затем присвоить первой версии документа, например:

**`Architecture & Implementation Guide v1.0`**

После этого уже можно будет коммитить её в репозиторий.

---

# Предлагаемая структура документации

```text
Project Expert AI/
│
├── app/
│   ├── ...
│
├── knowledge/
│   ├── regulations/
│   ├── parsed/
│   ├── registry/
│   └── ...
│
├── vision/
│   └── ...
│
├── docs/
│   │
│   ├── architecture/
│   │   ├── README.md
│   │   ├── PROJECT_ARCHITECTURE.md
│   │   ├── RAG_PIPELINE.md
│   │   ├── EMBEDDINGS.md
│   │   ├── DOCUMENT_PROCESSING.md
│   │   ├── KNOWLEDGE_BASE.md
│   │   ├── DOCUMENT_CHECKING.md
│   │   ├── VERSIONING.md
│   │   └── CHANGELOG.md
│   │
│   └── improvements/
│       ├── README.md
│       ├── ROADMAP.md
│       ├── v0.1/
│       │   ├── gramax.md
│       │   └── ...
│       └── CHANGELOG.md
│
└── tests/
    ├── README.md
    ├── skills/
    ├── reference/
    ├── cases/
    ├── results/
    └── logs/
```

Но **не надо создавать все эти файлы вслепую**. Сначала посмотрим, что уже есть в проекте.

---

# 1. Главный документ

Я предлагаю сделать:

```text
docs/architecture/PROJECT_ARCHITECTURE.md
```

Это будет основной документ, который я бы условно назвал:

> **Project Expert AI — Architecture & Implementation Guide**

В нём зафиксируем:

### 1.1. Назначение проекта

Что такое Project Expert AI:

> AI-система для автоматизированной проверки проектно-строительной документации на соответствие нормативным требованиям с использованием локальных LLM, RAG, нормативной базы, структурированного извлечения информации и специализированных алгоритмов обработки PDF.

И отдельно зафиксируем направление развития:

```text
ВК
 ↓
КР
 ↓
АР
 ↓
ЭОМ
 ↓
другие разделы
```

---

# 2. Как проект появился

Отдельный раздел:

```text
## История проекта
```

Там зафиксируем путь:

```text
PDF нормативных документов
        ↓
извлечение текста
        ↓
структурирование
        ↓
knowledge/
        ↓
RAG
        ↓
LLM
        ↓
проверка проектной документации
```

И отдельно отметим, что первоначально проект назывался **VKS Expert AI**, а затем был переименован в **Project Expert AI**.

Это кажется мелочью, но через полгода очень пригодится.

---

# 3. Полная структура проекта

Здесь нам нужно сделать **не просто список папок**, а объяснить назначение каждой.

Например:

```text
app/
```

— основной Python-код приложения.

```text
knowledge/
```

— нормативная база.

```text
knowledge/regulations/
```

— исходные нормативные документы.

```text
knowledge/parsed/
```

— результаты обработки документов.

```text
knowledge/registry/
```

— реестр нормативных документов и их версий.

```text
vision/
```

— компоненты компьютерного зрения / обработки PDF.

И т.д.

Причём мы должны зафиксировать **границу ответственности каждой папки**.

---

# 4. Отдельно описываем нормативную базу

Это очень важно после тех изменений, которые мы уже сделали.

Например:

```text
СП 30.13330.2020
```

не должен рассматриваться как несколько совершенно разных нормативных документов только потому, что существуют:

- базовая редакция;
- изменения;
- актуальная редакция.

У нас появилась концепция:

```text
Logical Regulation
        │
        ├── version 1
        ├── version 2
        ├── amendment 1
        ├── amendment 2
        └── current version
```

Это обязательно нужно подробно описать.

---

# 5. Самая важная часть — обработка PDF

Здесь я предлагаю описать **полный pipeline**.

То есть не просто:

> «мы парсим PDF».

А:

```text
PDF
 ↓
PDF parser
 ↓
text / layout extraction
 ↓
tables
 ↓
formulas
 ↓
images
 ↓
OCR
 ↓
normalization
 ↓
structured representation
 ↓
chunks
 ↓
metadata
 ↓
embeddings
 ↓
vector database
```

И здесь же зафиксировать наши технологии.

В частности, мы уже обсуждали:

- PDF-Extract-Kit;
- PaddleOCR;
- DocLayout-YOLO / YOLO;
- UniMERNet;
- pix2tex;
- распознавание формул;
- обработку таблиц;
- layout detection.

---

# 6. Отдельный документ про Embeddings

Я бы сделал:

```text
docs/architecture/EMBEDDINGS.md
```

И там буквально пошагово:

### Что такое embedding в нашем проекте

Например:

```text
Нормативный текст
        ↓
embedding model
        ↓
vector
        ↓
[0.013, -0.182, 0.721, ...]
```

Затем:

```text
chunk
metadata
embedding
```

и как они сохраняются.

Особенно важно описать:

### Что именно мы embedding'им

Не весь PDF целиком.

А:

```text
документ
 → структурные элементы
 → chunks
 → embeddings
```

И объяснить, **почему**.

---

# 7. Отдельный документ про RAG

```text
docs/architecture/RAG_PIPELINE.md
```

Здесь сделаем настоящую схему:

```text
                         ┌──────────────┐
                         │ User Query   │
                         └──────┬───────┘
                                ↓
                         Query processing
                                ↓
                          Query embedding
                                ↓
                       Vector retrieval
                                ↓
                    ┌───────────┴───────────┐
                    ↓                       ↓
               нормативы                metadata
                    ↓                       ↓
                    └───────────┬───────────┘
                                ↓
                         relevant chunks
                                ↓
                         context builder
                                ↓
                              LLM
                                ↓
                         Expert answer
                                ↓
                       evidence / citations
```

И здесь важно описать не только retrieval.

Нам нужно разделить:

### Retrieval

Что нашли?

### Ranking

Что из найденного важнее?

### Context construction

Что реально передали модели?

### Generation

Что модель ответила?

### Validation

Почему мы считаем ответ правильным или неправильным?

---

# 8. Очень важный момент — RAG ≠ обучение модели

Это обязательно нужно записать.

Сейчас мы **не обучаем Qwen на нормативной базе** в классическом смысле.

Мы строим:

> **RAG-систему поверх локальной LLM.**

То есть:

```text
LLM
+
нормативная база
+
embeddings
+
retrieval
=
Expert AI
```

А уже позднее можем рассматривать:

- fine-tuning;
- LoRA;
- instruction tuning;
- специализированную модель классификации;
- reranker;
- отдельные модели для OCR/formulas/layout.

Это нужно чётко отделить.

---

# 9. Затем — механизм проверки документации

Здесь зафиксируем то, что мы сейчас уже реализовали.

В том числе:

```text
POST /api/checks/{document_id}
```

и механизм:

```text
document
 ↓
first pass
 ↓
retrieved regulations
 ↓
LLM analysis
 ↓
findings
 ↓
report
```

Также обязательно сохранить наше недавнее изменение:

```text
max_pages
```

и:

```text
check_scope.limited
```

а также то, что система сохраняет **полное количество страниц документа**, даже если тестовый запуск ограничен.

Это как раз тот тип архитектурных решений, который через несколько месяцев очень легко забыть.

---

# 10. А вот дальше я предлагаю сделать действительно важное улучшение

## `tests/`

Это должна быть **не просто папка с unit-тестами**.

Нам нужна система оценки Expert AI.

И твоя идея здесь очень правильная.

---

# Skill → Reference → Result

Я предлагаю зафиксировать такую модель:

```text
SKILL
 ↓
что Expert AI должен уметь проверять

REFERENCE
 ↓
какой результат является правильным

TEST CASE
 ↓
конкретный документ / фрагмент

MODEL
 ↓
полученный ответ

COMPARISON
 ↓
ожидаемый vs фактический

SCORE
 ↓
качество
```

Например:

### Skill

> Проверить диаметр трубопровода внутреннего водопровода.

### Reference

```text
СП 30.13330.2020
пункт X.X
```

Ожидаемый вывод:

```text
Диаметр должен быть не менее ...
```

### Input

Конкретный фрагмент проектной документации.

### Actual

Ответ Expert AI.

### Comparison

| Параметр | Reference | Expert AI |
|---|---|---|
| Норма | ... | ... |
| Пункт СП | ... | ... |
| Значение | ... | ... |
| Вывод | Нарушение | Нарушение |
| Citation | есть | есть |
| Correct | ✅ | |

---

# 11. Это можно превратить в систему Benchmark

И я бы именно так это и назвал:

```text
Project Expert AI Benchmark
```

Тогда мы сможем сравнивать:

```text
Model A
Model B
Model C

RAG v1
RAG v2
RAG v3

Chunking v1
Chunking v2

Embedding model A
Embedding model B
```

И получать:

```text
accuracy
precision
recall
citation accuracy
hallucination rate
false positive
false negative
```

Это уже будет не просто «кажется, модель стала лучше».

Мы сможем сказать:

> RAG v2 повысил правильность определения нормативного требования с 78% до 91%.

---

# 12. Административная страница

Твоя идея здесь тоже правильная, но я бы немного изменил формулировку.

Не:

> «страница обучения модели»

а:

> **AI Evaluation & Training Administration**

Потому что первоначально мы будем не столько обучать саму LLM, сколько **управлять знаниями, тестами и оценкой модели**.

Например:

```text
/admin/ai
```

и разделы:

```text
Models
Knowledge
Skills
References
Test Cases
Runs
Results
Logs
Benchmark
```

---

# 13. Что будет происходить через интерфейс

Например:

### Skill

```text
SK-001
Проверка диаметров труб ВК
```

### Reference

```text
REF-001

СП 30.13330.2020
п. 7.2.1

Ожидаемое правило:
...
```

### Test case

```text
TC-001

Документ:
example_project.pdf

Страница:
43

Проверяемый параметр:
диаметр трубопровода
```

### Run

```text
RUN-2026-09-05-001
```

### Result

```text
Expected: violation
Actual: violation

Expected norm: SP 30.13330.2020 §7.2.1
Actual norm: SP 30.13330.2020 §7.2.1

Score: PASS
```

И обязательно сохраняем **raw log**.

---

# 14. Версионирование улучшений

Здесь твоя идея особенно полезна.

Папка:

```text
docs/improvements/
```

или, если хотим сделать её максимально очевидной:

```text
improvements/
```

Я бы выбрал второй вариант.

А внутри:

```text
improvements/
│
├── README.md
├── ROADMAP.md
│
├── v0.1/
│   ├── gramax.md
│   ├── chunking.md
│   └── ...
│
├── v0.2/
│
└── CHANGELOG.md
```

---

# 15. Gramax как источник улучшений

И вот здесь мы можем использовать предыдущий разбор статьи:

> «Как мы автоматизировали чанкование для RAG в Gramax»

Мы не должны просто написать:

> «посмотреть Gramax».

Нужно создать конкретную карточку:

```text
improvements/v0.1/gramax.md
```

Например:

```text
# Gramax — идеи для Project Expert AI

## Source

Статья ...

## Problem

Как сейчас работает chunking у нас.

## Gramax approach

...

## What may be useful

...

## Applicability

High / Medium / Low

## Proposed implementation

...

## Risks

...

## Status

TODO
```

То есть `improvements` станет **журналом инженерных идей**, а не свалкой заметок.

---

# 16. И главное — связь трёх систем

В конечном итоге я предлагаю получить такую архитектуру документации:

```text
                    PROJECT EXPERT AI
                           │
             ┌─────────────┼─────────────┐
             │             │             │
             ▼             ▼             ▼
       ARCHITECTURE    IMPROVEMENTS     TESTS
             │             │             │
             │             │             │
      как работает     что изменить    как проверить
             │             │             │
             └─────────────┼─────────────┘
                           ▼
                     GITHUB HISTORY
                           │
                           ▼
                     VERSIONED AI
```

И тогда каждый новый шаг будет иметь цепочку:

```text
Problem
   ↓
Improvement
   ↓
Implementation
   ↓
Test
   ↓
Benchmark
   ↓
Result
   ↓
New version
```

Это, на мой взгляд, **намного правильнее**, чем просто продолжать добавлять код в проект.

---

## Что предлагаю сделать сейчас

Я бы **не создавал пока документы вслепую**.

Следующий шаг — провести **полный аудит текущего репозитория Project Expert AI**:

1. получить фактическую структуру GitHub;
2. посмотреть текущие `app/`, `knowledge/`, `vision/`;
3. посмотреть последние коммиты;
4. найти реализацию parsing;
5. найти реализацию chunking;
6. найти embedding;
7. найти vector storage;
8. найти retrieval/RAG;
9. найти `first_pass`;
10. найти API проверки;
11. восстановить текущий lifecycle документа;
12. сопоставить это с тем, что мы уже обсуждали;
13. выявить места, где наша будущая инструкция **не соответствует фактическому коду**.

И только после этого написать **`Architecture & Implementation Guide v1.0`**.

Я уже проверил поиск GitHub по названию `Project Expert AI`, но точного репозитория с таким названием среди результатов не нашёл. Поэтому **не хочу случайно изменить чужой репозиторий**. Если ты дашь мне ссылку на наш GitHub-репозиторий (или точное `owner/repository`), я смогу провести этот аудит и затем уже сам создать папки `docs/architecture`, `improvements` и `tests` новыми коммитами.

---

## Ассистент

Нашёл репозиторий. Это именно тот проект, который нам нужен: `Dach1980/VKS_Expert_AI`. Уже по верхнему уровню видно, что текущая реализация заметно богаче, чем я описал в предыдущем сообщении: есть отдельные `api`, `checking`, `knowledge`, `llm`, `rag`, `reporting`, `semantic`, `skills`, а также `frontend`, `vision`, `config`, `tests` и диагностические скрипты. fileciteturn1file0L1-L10 fileciteturn2file0L1-L10

Поэтому **сейчас я бы не создавал документацию по предполагаемой архитектуре**. Сначала нужно восстановить фактическую архитектуру из кода.

И я предлагаю немного изменить наш первоначальный план.

## Что именно будем делать

### Этап 1. Полный технический аудит текущего проекта

Я последовательно разберу:

```text
app/
├── api/
├── checking/
├── knowledge/
├── llm/
├── rag/
├── reporting/
├── semantic/
└── skills/

knowledge/
frontend/
vision/
config/
scripts/
tests/
```

Отдельно посмотрю диагностические скрипты — их у нас уже довольно много, включая диагностику распознавания формул и группировки/рендеринга. fileciteturn1file0L2-L2

### Этап 2. Восстановим настоящий pipeline

Не теоретический, а **по фактическому коду**:

```text
Проектная документация
        ↓
загрузка
        ↓
PDF processing
        ↓
структурирование
        ↓
semantic parsing
        ↓
chunking
        ↓
embedding
        ↓
knowledge / vector storage
        ↓
retrieval
        ↓
RAG
        ↓
LLM
        ↓
checking
        ↓
reporting
        ↓
результат эксперта
```

Причём на каждом переходе я хочу установить:

- какой файл;
- какая функция;
- какой класс;
- какие данные входят;
- какие данные выходят;
- где сохраняются;
- какие metadata используются.

---

# Очень важное уточнение про Embedding

В первоначальной инструкции я написал `embedding model → vector database` как общую схему.

Но для нашей документации этого недостаточно.

Нам надо установить **точно**:

```text
какая embedding-модель
        ↓
какая размерность vector
        ↓
что именно превращается в vector
        ↓
какой preprocessing
        ↓
какой chunk
        ↓
какие metadata
        ↓
где vector хранится
        ↓
как выполняется similarity search
```

И отдельно ответить на вопрос:

> **Используем ли мы сейчас embedding только для нормативной базы или также embedding проектной документации?**

Это принципиально для понимания всей архитектуры.

---

# Аналогично с RAG

Мы не будем писать просто:

> «В проекте реализован RAG».

Мы восстановим конкретно:

```text
USER / CHECKING REQUEST
          ↓
       query
          ↓
    query embedding
          ↓
      retrieval
          ↓
     candidates
          ↓
      filtering
          ↓
       ranking
          ↓
       context
          ↓
        prompt
          ↓
         LLM
          ↓
       response
```

И выясним, **какие из этих стадий реально существуют сейчас**, а какие пока являются нашей будущей архитектурой.

---

# Затем создадим документацию

Я предлагаю итоговую структуру немного изменить:

```text
docs/
│
├── architecture/
│   ├── README.md
│   ├── PROJECT_ARCHITECTURE.md
│   ├── PROJECT_STRUCTURE.md
│   ├── DOCUMENT_PIPELINE.md
│   ├── KNOWLEDGE_BASE.md
│   ├── EMBEDDINGS.md
│   ├── RAG_PIPELINE.md
│   ├── CHECKING_PIPELINE.md
│   ├── VERSIONING.md
│   └── CHANGELOG.md
│
├── improvements/
│   ├── README.md
│   ├── ROADMAP.md
│   ├── CHANGELOG.md
│   └── v0.1/
│       ├── gramax.md
│       └── ...
│
└── testing/
    ├── README.md
    ├── SKILLS.md
    ├── REFERENCES.md
    ├── TEST_CASES.md
    ├── BENCHMARK.md
    ├── RESULTS.md
    └── logs/
```

Я специально предлагаю **`testing/` внутри `docs/`**, а существующий `tests/` оставить для программных автоматизированных тестов. Так мы не смешаем:

```text
tests/
    технические тесты кода

docs/testing/
    методология проверки качества AI
```

Это будет гораздо чище.

---

# И ещё одно архитектурное решение

Я бы не называл будущую админскую страницу просто «обучением модели».

Лучше:

> **AI Evaluation / Training**

Потому что у нас будет три разных процесса:

### 1. Knowledge

Что модель знает через RAG.

### 2. Skill

Что она должна уметь делать.

### 3. Evaluation

Насколько хорошо она это делает.

А **Training** появится позднее, если мы действительно начнём fine-tuning/LoRA.

Получится:

```text
                 PROJECT EXPERT AI
                         │
        ┌────────────────┼────────────────┐
        ↓                ↓                ↓
    KNOWLEDGE           SKILLS         EVALUATION
        │                │                │
       RAG          что проверить    как проверить
        │                │                │
        └────────────────┼────────────────┘
                         ↓
                        LLM
                         ↓
                      RESULT
                         ↓
                    BENCHMARK
```

---

# Версионирование

Предлагаю версию документации привязать **не к версии LLM**, а к версии архитектуры проекта.

Например:

```text
Architecture Documentation
v1.0
```

означает:

> зафиксированное состояние архитектуры Project Expert AI на момент создания документа.

Дальше:

```text
v1.1
```

— небольшие изменения;

```text
v2.0
```

— существенное изменение архитектуры.

А для улучшений отдельно:

```text
improvements/v0.1
improvements/v0.2
...
```

И каждое улучшение будет иметь статус:

```text
IDEA
↓
PLANNED
↓
IN PROGRESS
↓
IMPLEMENTED
↓
TESTED
↓
ACCEPTED
```

---

## И самое главное

Я предлагаю сделать документацию **не статической**.

В каждом существенном изменении:

```text
код
 ↓
коммит
 ↓
документация
 ↓
тест
 ↓
результат
```

То есть GitHub будет одновременно хранить:

**что мы построили → почему → как работает → что хотим улучшить → как проверили → какой получили результат.**

Это особенно важно для Project Expert AI, потому что проект уже начинает становиться достаточно сложным, и через несколько месяцев восстановить цепочку решений только по Python-коду будет практически невозможно.

**Следующим шагом я предлагаю провести именно этот аудит репозитория, а не писать пока саму инструкцию.** После аудита я сначала покажу тебе структуру и найденный фактический pipeline на согласование. И только после твоего «да» мы сформируем `Architecture & Implementation Guide v1.0` и запишем его в GitHub отдельным коммитом.

---

## Пользователь

**проведи именно этот аудит репозитория, а не пиши пока саму инструкцию.** После аудита покажи мне структуру и найденный фактический pipeline на согласование. И только после моего «да» мы сформируем `Architecture & Implementation Guide v1.0` и запишем его в GitHub отдельным коммитом.  

---

## Ассистент

Да. Я провёл **именно аудит фактического состояния репозитория `Dach1980/VKS_Expert_AI` на ветке `main`**, не создавая пока никакой архитектурной инструкции и не внося изменений.

И уже сейчас видно важное: фактическая архитектура проекта **сложнее**, чем её можно было бы описать просто как «PDF → embeddings → FAISS → RAG → LLM». В проекте уже появились отдельные уровни **Skill → visual evidence → normative routing → retrieval → requirement extraction → deterministic comparison → LLM decision → audit/report**.

Ниже предлагаю зафиксировать результаты аудита для нашего согласования.

---

# 1. Что сейчас фактически находится в репозитории

Репозиторий:

`Dach1980/VKS_Expert_AI`

Основная ветка: `main`.

Корневая структура сейчас включает:

```text
VKS_Expert_AI/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── app/
│   ├── api/
│   ├── checking/
│   ├── knowledge/
│   ├── llm/
│   ├── rag/
│   ├── reporting/
│   ├── semantic/
│   └── skills/
│
├── config/
├── debug/
├── frontend/
├── knowledge/
├── scripts/
├── tests/
├── vision/
│
├── diagnose_formula_recognition.py
├── diagnose_group_render.py
└── diagnose_groups.py
```

Это подтверждается непосредственно деревом репозитория, а не старым описанием проекта. fileciteturn4file0L2-L2

При этом README пока остаётся очень кратким и описывает проект как локальный AI-ассистент для проверки ВК с использованием Python, LM Studio, Qwen, RAG, OCR, Vision и Rules Engine. fileciteturn39file0L2-L2

---

# 2. Фактическая архитектура сейчас

Я бы сейчас разделил её на **два связанных pipeline**.

## Pipeline A — построение нормативной базы

```text
Нормативный PDF
      │
      ▼
PDFPageProcessor
      │
      ├── страницы
      ├── текстовые блоки
      ├── bbox
      └── parsed JSON
      │
      ▼
Structure Parser
      │
      ├── разделы
      ├── пункты
      └── приложения
      │
      ▼
Formula extraction / FormulaIndexer
      │
      ├── formula image
      ├── LaTeX
      ├── bbox
      └── context
      │
      ▼
PageEnricher
      │
      ├── текст
      ├── формулы
      └── enriched page
      │
      ▼
DocumentChunkBuilder
      │
      ├── text chunks
      └── formula_context chunks
      │
      ▼
EmbeddingBuilder
      │
      ▼
LM Studio Embedding API
      │
      │ text-embedding-nomic-embed-text-v1.5
      ▼
vectors
      │
      ▼
FAISS IndexFlatIP
      │
      ├── index.faiss
      ├── vectors.npy
      └── metadata.json
```

Это уже реализовано в коде.

`SPIndexBuilder` непосредственно связывает эти этапы: обработку страниц, структурный парсер, enrichment, chunks и embeddings. fileciteturn30file0L2-L2

---

# 3. Нормативный документ уже имеет правильную модель версий

Это особенно важно.

Сейчас используется:

```text
Logical Document
      │
      ├── Version 1
      ├── Version 2
      ├── Amendment
      └── Current Version
```

То есть:

```text
СП 30.13330.2020
        │
        ├── base
        ├── amendment №...
        └── current
```

А не отдельные независимые документы.

`DocumentRegistry` содержит `documents[]`, внутри которых находятся `versions[]`, а активная версия выбирается явно пользователем. fileciteturn21file0L2-L2

`KnowledgeStorage` затем строит отдельное дерево хранения для каждой версии:

```text
vector_index_root/
└── document_id/
    └── version_id/
        ├── pages/
        ├── enriched/
        ├── document_chunks/
        └── embeddings/
```

Это архитектурно очень важный элемент проекта. fileciteturn16file0L2-L2

---

# 4. Что именно является chunk

Здесь обнаружилось **два поколения chunking-кода**.

### Старый/экспериментальный

```text
app/knowledge/chunk_builder.py
```

Он ориентирован преимущественно на формулы и содержит старые абсолютные пути.

### Текущий основной

```text
app/knowledge/document_chunk_builder.py
```

Именно его вызывает текущий `SPIndexBuilder`. fileciteturn30file0L2-L2

Он создаёт два основных типа:

### `text`

```json
{
  "chunk_id": "...",
  "type": "text",
  "document": "...",
  "document_id": "...",
  "version": "...",
  "page": 12,
  "location": {
    "page": 12,
    "bbox": [...],
    "pdf": "..."
  },
  "content": {
    "text": "..."
  },
  "embedding_text": "..."
}
```

### `formula_context`

Это уже значительно интереснее:

```text
текст ДО формулы
        +
формула LaTeX
        +
текст ПОСЛЕ формулы
```

И embedding-текст дополнительно содержит:

```text
дисциплина = ВК
система = внутренний водопровод
тема = гидравлический расчет
```

То есть формула уже не индексируется как изолированная картинка. Она превращается в **семантический нормативный фрагмент**. fileciteturn15file0L2-L2

---

# 5. Embeddings — фактическая реализация

Сейчас embeddings **не генерирует Qwen**.

Используется отдельная embedding-модель через LM Studio:

```text
text-embedding-nomic-embed-text-v1.5
```

Клиент:

```text
app/rag/embedding_client.py
```

Он обращается к:

```text
http://localhost:1234/v1
```

через OpenAI-compatible API. fileciteturn8file0L2-L2

Фактически:

```text
chunk.embedding_text
        │
        ▼
EmbeddingClient
        │
        ▼
LM Studio
        │
        ▼
text-embedding-nomic-embed-text-v1.5
        │
        ▼
float vector
```

---

# 6. Векторная база фактически — FAISS

Используется:

```python
faiss.IndexFlatIP
```

При этом перед добавлением в индекс выполняется:

```python
faiss.normalize_L2(vectors)
```

Таким образом, текущая схема фактически использует **cosine similarity через normalized inner product**.

Хранятся три компонента:

```text
index.faiss
vectors.npy
metadata.json
```

`EmbeddingBuilder` делает именно это. fileciteturn7file0L2-L2

### Важное замечание

В коде встречаются упоминания:

```text
ChromaDB
Graph-RAG
```

но **текущая рабочая реализация их не использует**.

Это нужно будет явно разделить в будущей документации:

```text
CURRENT
FAISS

PLANNED / EXPERIMENTAL
ChromaDB
Graph-RAG
```

---

# 7. RAG сейчас значительно сложнее обычного vector search

Фактический RAG:

```text
User Question
      │
      ▼
QueryClassifier
      │
      ▼
QueryIntent
      │
      ├── discipline
      ├── system
      ├── topic
      └── keywords
      │
      ▼
Enhanced Query
      │
      ▼
Retriever
      │
      ├── FAISS semantic search
      ├── lexical scoring
      └── formula scoring
      │
      ▼
Candidate Results
      │
      ▼
EvidenceValidator
      │
      ├── FAISS score
      ├── engineering relevance
      ├── query relevance
      ├── completeness
      ├── formula bonus
      └── direct normative bonus
      │
      ▼
Validated Evidence
      │
      ▼
ContextBuilder
      │
      ▼
LLM
      │
      ▼
Answer
```

Это уже реально существующая архитектура `RAGPipeline`. fileciteturn10file0L2-L2

---

# 8. Retriever — не просто FAISS

Это один из самых важных результатов аудита.

`Retriever` делает:

### 1. Semantic retrieval

```text
query
 ↓
EmbeddingClient
 ↓
FAISS
```

### 2. Lexical retrieval

Дополнительно анализируются совпадения нормативных терминов.

Например для диаметра добавляются специальные термины:

```text
диаметр
труб
трубопровод
условный проход
Ду
DN
```

### 3. Formula retrieval

Для вопросов, связанных с формулами, `formula_context` получает дополнительный вес.

То есть фактически:

```text
Final Retrieval Score
=
semantic similarity
+
lexical score
+
formula bonus
```

`Retriever` это реализует напрямую. fileciteturn9file0L2-L2

---

# 9. А в нормоконтроле появился ещё один RAG-слой

Для реальной проверки документа используется уже не только обычный `RAGPipeline`.

Основной audit retrieval:

```text
app/rag/audit_retrieval.py
```

Он работает так:

```text
Visual Candidate
      │
      ▼
Normative Router
      │
      ▼
Applicable SPs
      │
      ▼
Retriever(s)
      │
      ▼
Normative candidates
      │
      ▼
Value relevance
      │
      ▼
Normative context
```

То есть теперь проект делает **routing нормативной базы перед retrieval**.

Это принципиально правильнее, чем:

```text
весь FAISS
   ↓
найди что-нибудь похожее
```

`audit_retrieval.py` сначала определяет допустимый нормативный scope через `route_candidate()`, затем ищет только в разрешённых нормативных документах. fileciteturn24file0L2-L2

---

# 10. Normative Router

Сейчас уже есть:

```text
app/rag/normative_router.py
```

Он определяет, например:

```text
internal_water
external_water
internal_wastewater
external_wastewater
```

и выбирает применимые СП.

Например:

```text
Внутренний водоотвод
        ↓
СП 30.13330.2020

Наружный водоотвод
        ↓
СП 32.13330.2018
```

Router намеренно старается быть консервативным и не придумывать нормативный источник. fileciteturn34file0L2-L2

---

# 11. После retrieval идёт извлечение именно нормативного требования

Есть отдельный компонент:

```text
app/rag/normative_requirement.py
```

Он преобразует найденный текст примерно в:

```json
{
  "norm": "...",
  "version": "...",
  "clause": "...",
  "requirement": "...",
  "parameter": "...",
  "operator": ">=",
  "normative_value": 100,
  "normative_unit": "мм",
  "page": 25
}
```

То есть RAG выдаёт не просто:

> похожий кусок текста

а система пытается получить:

```text
Норма
Пункт
Требование
Параметр
Оператор
Нормативное значение
Единица
Страница
```

Это уже основа **аудируемого RAG**, а не обычного chatbot RAG. fileciteturn25file0L2-L2

---

# 12. Проверка проектного документа — отдельный pipeline

И здесь произошёл самый существенный архитектурный переход.

Текущий pipeline нормоконтроля:

```text
Проектный PDF
      │
      ▼
Render page
      │
      ▼
Vision LLM
      │
      ▼
Visual candidates
      │
      ▼
Skill
      │
      ▼
Filter candidate
      │
      ▼
Normative Router
      │
      ▼
Audit Retrieval
      │
      ▼
Normative Requirement
      │
      ▼
LLM Decision
      │
      ▼
Deterministic Numeric Comparison
      │
      ▼
Audit Finding
      │
      ▼
Evidence image
      │
      ▼
Report
```

Это уже реализуется в `resilient.py`. fileciteturn23file0L2-L2

---

# 13. Skill уже является отдельным архитектурным объектом

В проекте есть:

```text
app/skills/registry.py
```

И Skill определяет не просто prompt.

Он содержит:

```text
Skill
 ├── checks
 ├── what_to_find
 ├── fact_types
 ├── parameters
 ├── systems
 ├── segments
 ├── normative_documents
 ├── requirement_type
 ├── numeric_comparison
 ├── evidence_required
 ├── violation_when
 ├── compliant_when
 └── unchecked_when
```

Это очень важный результат.

То есть ваша будущая концепция:

> Skill = что эксперт должен проверять

**уже частично реализована в коде.**

`registry.py` прямо определяет Skill как экспертную спецификацию того, что искать, какие факты извлекать, как маршрутизировать нормативные источники и какие доказательства требуются. fileciteturn26file0L2-L2

---

# 14. Сейчас Skill → Vision работает несколько иначе, чем обычный RAG

Для каждой страницы:

```text
1 страница
     │
     ▼
один Vision проход
     │
     ▼
кандидаты
     │
     ├── check_id
     ├── parameter
     ├── project_value
     ├── evidence_text
     ├── bbox
     └── confidence
```

Затем каждый кандидат идёт отдельно в нормативный поиск.

Это важная оптимизация:

```text
НЕ:

13 Skill checks
×
13 Vision calls

а:

1 Vision call
      ↓
13 возможных check routes
```

В `resilient.py` это прямо отражено как один визуальный проход страницы с последующей маршрутизацией по Skill checks. fileciteturn23file0L2-L2

---

# 15. Deterministic logic уже отделена от LLM

Это ещё один очень хороший архитектурный момент.

Сейчас:

```text
LLM
 ↓
предварительное решение

      +
      
deterministic_numeric_comparison()
 ↓
финальная проверка числового соответствия
```

То есть мы уже не полагаемся исключительно на LLM при сравнении:

```text
проект = 100 мм
норма = не менее 110 мм
```

Это проверяется программно.

И это должно обязательно попасть в будущий Architecture Guide.

---

# 16. Evidence и auditability

Система сохраняет:

```text
page
bbox
evidence_text
evidence_image
norm
clause
normative_requirement
project_value
normative_value
comparison
confidence
skill_id
```

То есть результат уже задуман как:

```text
Finding
   │
   ├── проектное доказательство
   ├── нормативное доказательство
   ├── сравнение
   └── итог
```

Это значительно сильнее обычного:

> «ИИ считает, что здесь нарушение».

---

# 17. Отдельно реализована отказоустойчивость

В проекте есть:

```text
checkpoint.json
```

и retry:

```text
MAX_PAGE_RETRIES = 3
```

Если обработка страницы прерывается, система может продолжать работу с checkpoint.

Также существует background job:

```text
start_check_job()
```

с:

```text
queued
preparing
visual
normative
retry
completed
error
```

и расчётом:

```text
pages_completed
average_seconds_per_page
estimated_remaining_seconds
```

fileciteturn22file0L2-L2

Это тоже является частью реальной архитектуры, а не будущего плана.

---

# 18. LM Studio сейчас выполняет две разные роли

Это важно не смешать в документации.

## Embedding

```text
LM Studio
└── text-embedding-nomic-embed-text-v1.5
```

## LLM / Vision

```text
LM Studio
└── Qwen / совместимая chat/vision модель
```

`LMStudioClient` автоматически выбирает доступную chat-модель из списка LM Studio, отдавая приоритет Qwen/VL/Qwen3.5 вариантам. fileciteturn20file0L2-L2

Таким образом:

```text
                 LM Studio
                /         \
               /           \
       Embedding API      Chat API
            │                 │
            ▼                 ▼
       Nomic Embed       Qwen / Vision
            │                 │
            ▼                 ▼
          FAISS           Analysis
```

---

# 19. Что я считаю текущим Production-like pipeline

После аудита я бы сейчас **не описывал архитектуру одним pipeline**.

Я предлагаю считать фактической архитектурой вот это:

```text
                 ┌──────────────────────────────┐
                 │     NORMATIVE KNOWLEDGE      │
                 └──────────────────────────────┘
                              │
                         Regulatory PDF
                              │
                              ▼
                       PDFPageProcessor
                              │
                              ▼
                     Structure / Formula
                              │
                              ▼
                         PageEnricher
                              │
                              ▼
                    DocumentChunkBuilder
                              │
                              ▼
                    EmbeddingClient
                              │
                              ▼
                     LM Studio Embedding
                              │
                              ▼
                            FAISS
                              │
                       metadata + vectors
                              │
                              │
                              ▼
┌───────────────────────────────────────────────────────────────┐
│                     PROJECT DOCUMENT AUDIT                    │
└───────────────────────────────────────────────────────────────┘
                              │
                       Project PDF
                              │
                              ▼
                       Page rendering
                              │
                              ▼
                         Vision LLM
                              │
                              ▼
                       Visual candidates
                              │
                              ▼
                            Skill
                              │
                              ▼
                     Normative Router
                              │
                              ▼
                       Audit Retrieval
                              │
                              ▼
                  Normative Requirement
                              │
                              ▼
                      LLM Decision
                              │
                              ▼
              Deterministic comparison
                              │
                              ▼
                           Finding
                              │
                ┌─────────────┴─────────────┐
                ▼                           ▼
        Project evidence            Normative evidence
                │                           │
                └─────────────┬─────────────┘
                              ▼
                         Audit Report
```

**Вот эту схему я считаю наиболее близкой к реальному состоянию кода на сегодня.**

---

# 20. Что при аудите обнаружилось как технический долг

Это особенно важно перед написанием Guide.

### №1. Два поколения chunk builder

Есть:

```text
chunk_builder.py
document_chunk_builder.py
```

Но текущий основной путь использует второй.

Нужно будет в документации явно отметить:

```text
CURRENT:
DocumentChunkBuilder

LEGACY / EXPERIMENTAL:
ChunkBuilder
```

---

### №2. Два поколения embedding rebuild

Есть:

```text
app/knowledge/embedding_builder.py
```

и:

```text
app/rag/rebuild_embeddings.py
```

Но основной современный `SPIndexBuilder` использует:

```text
EmbeddingBuilder
```

Поэтому второй нужно будет классифицировать как legacy/diagnostic или отдельно разобраться, почему он ещё нужен.

---

### №3. Старые абсолютные пути

В некоторых старых инструментах присутствуют:

```text
D:\Projects\VKS_Expert_AI\...
```

Это не соответствует новой version-aware архитектуре `KnowledgeStorage`.

Это технический долг.

---

### №4. Есть старая и новая концепция индекса

Есть старый:

```text
knowledge/normative_index.py
```

который создаёт clause-oriented JSON index.

Но текущий retrieval работает через:

```text
FAISS + metadata
```

Поэтому будущий Guide должен различить:

```text
Structural normative index
        ≠
Vector retrieval index
```

Это **не одно и то же**.

---

### №5. `ContextBuilder` пока не полностью version-aware

Основной pipeline уже передаёт версию, но `ContextBuilder` содержит жёстко заданный текст:

```text
СП 30.13330.2020
Раздел:
5.3 ...
```

То есть архитектурно этот компонент ещё содержит следы первоначального proof-of-concept.

Это нужно обязательно отметить.

---

### №6. QueryClassifier пока rule-based

Сейчас это не LLM classifier:

```text
keywords → system/topic
```

Это хорошо для детерминизма, но пока ограничено.

---

### №7. Retrieval пока не полноценный hybrid search engine

Хотя фактически используется:

```text
FAISS
+
lexical scoring
+
formula scoring
```

это ещё не полноценный:

```text
BM25
+
dense retrieval
+
reranker
```

Поэтому в Guide я бы не называл его «полноценным hybrid retrieval» без оговорки.

Правильнее:

> **Dense FAISS retrieval with deterministic lexical/formula re-ranking.**

---

# 21. Самое важное наблюдение аудита

На мой взгляд, проект уже перешёл через несколько стадий:

```text
Stage 1
PDF → text

Stage 2
PDF → chunks → embeddings → FAISS

Stage 3
FAISS → RAG → LLM

Stage 4
RAG → evidence validation

Stage 5
Skill → Vision → RAG → normative requirement

Stage 6
Skill → evidence → deterministic comparison → audit report
```

**Сейчас мы фактически на Stage 6.**

И поэтому будущая `Architecture & Implementation Guide v1.0` должна описывать не просто RAG.

Она должна описывать **всю систему Project Expert AI**, где RAG является одним из компонентов экспертной проверки.

---

# 22. Предлагаемая структура будущего Guide

После твоего согласования аудита я предлагаю уже на следующем шаге сформировать:

```text
Architecture & Implementation Guide v1.0
│
├── 1. Project purpose
├── 2. Architecture principles
├── 3. Repository structure
├── 4. Regulatory knowledge model
├── 5. Document/version registry
├── 6. PDF ingestion pipeline
├── 7. Structure extraction
├── 8. Formula recognition
├── 9. Page enrichment
├── 10. Chunking
├── 11. Embedding architecture
├── 12. FAISS vector index
├── 13. Query classification
├── 14. Retrieval
├── 15. Normative routing
├── 16. Evidence validation
├── 17. Normative requirement extraction
├── 18. Skill architecture
├── 19. Visual audit pipeline
├── 20. Deterministic engineering comparison
├── 21. LLM decision layer
├── 22. Evidence and traceability
├── 23. Reports
├── 24. Background jobs
├── 25. Checkpoints and recovery
├── 26. Current limitations
├── 27. Legacy components
├── 28. Current vs planned architecture
├── 29. Testing and evaluation
├── 30. Versioning rules
└── 31. Future evolution
```

И только **после твоего «да»** я сформирую этот документ и запишу его отдельным коммитом.

---

# 23. И ещё одно — это важно для будущей папки `improvements`

Аудит показал, что нам действительно нужна отдельная область:

```text
improvements/
```

Но я бы **не смешивал её с Architecture Guide**.

Получится:

```text
docs/
│
├── architecture/
│   └── Architecture & Implementation Guide v1.0
│
├── evaluation/
│   └── ...
│
└── improvements/
    ├── README.md
    ├── CHANGELOG.md
    ├── ROADMAP.md
    │
    ├── v0.1/
    │   ├── gramax.md
    │   └── ...
    │
    └── v0.2/
        └── ...
```

А уже туда мы будем складывать:

```text
IDEA
↓
ANALYZED
↓
PLANNED
↓
IMPLEMENTED
↓
TESTED
↓
ACCEPTED
```

Например, статья Gramax попадёт именно туда, потому что **это идея по улучшению chunking**, а не часть текущей реализации.

---

## Мой вывод по аудиту

**Я предлагаю считать приведённую выше архитектуру фактической текущей архитектурой Project Expert AI.**

Особенно предлагаю зафиксировать четыре принципа:

1. **Knowledge Base ≠ RAG ≠ Skill ≠ Evaluation.**
2. **FAISS сейчас является фактическим vector store.**
3. **Embedding выполняется отдельной embedding-моделью через LM Studio.**
4. **Нормоконтроль уже является многоступенчатой системой:**

```text
Skill
→ Vision
→ Evidence
→ Normative Routing
→ RAG
→ Normative Requirement
→ Deterministic Comparison
→ LLM Decision
→ Report
```

И только после твоего согласования я перейду к следующему шагу: **сформирую `Architecture & Implementation Guide v1.0` на основании именно этого аудита и затем одним отдельным Git-коммитом добавлю его в репозиторий.**

---

## Пользователь

Я предлагаю инструкцию представить в таком следующем подробном виде

---

## Ассистент

Да. Я вижу предложенную тобой структуру — это именно тот документ, который мы должны использовать как **каркас будущего `Architecture & Implementation Guide v1.0`**.

При этом я бы сейчас **не переписывал её заново и не фиксировал в GitHub**. Сначала нужно согласовать саму структуру и несколько важных архитектурных уточнений, которые выявил аудит.

### Что я предлагаю принять за основу

Будущий Guide будет не одним коротким README, а подробной документацией:

```text
docs/
├── architecture/
│   ├── README.md
│   ├── PROJECT_ARCHITECTURE.md
│   ├── PROJECT_STRUCTURE.md
│   ├── DOCUMENT_PIPELINE.md
│   ├── KNOWLEDGE_BASE.md
│   ├── EMBEDDINGS.md
│   ├── RAG_PIPELINE.md
│   ├── CHECKING_PIPELINE.md
│   ├── VERSIONING.md
│   └── CHANGELOG.md
│
├── improvements/
│   ├── README.md
│   ├── ROADMAP.md
│   ├── CHANGELOG.md
│   └── v0.1/
│       ├── gramax.md
│       └── ...
│
└── testing/
    ├── README.md
    ├── SKILLS.md
    ├── REFERENCES.md
    ├── TEST_CASES.md
    ├── BENCHMARK.md
    ├── RESULTS.md
    └── logs/
```

И здесь я согласен с твоей логикой:

- `architecture/` — **как система устроена сейчас**;
- `improvements/` — **что мы хотим изменить и почему**;
- `testing/` — **как мы определяем, стало ли лучше**;
- `tests/` в корне остаётся техническими тестами Python-кода.

Это разделение я считаю правильным.

---

## Но есть важное изменение относительно первоначального варианта

Я предлагаю не пытаться запихнуть всё содержание в один файл.

`Architecture & Implementation Guide v1.0` будет **главным документом-оглавлением и картой архитектуры**, а перечисленные `.md` — его подробными разделами.

То есть:

```text
Architecture & Implementation Guide v1.0
                    │
       ┌────────────┼────────────┐
       ↓            ↓            ↓
 Architecture   Improvements   Testing
       │
       ├── Project Structure
       ├── Document Pipeline
       ├── Knowledge Base
       ├── Embeddings
       ├── RAG
       ├── Checking
       └── Versioning
```

Так через полгода мы сможем открыть `README.md` и понять всю систему, а затем провалиться в нужный технический раздел.

---

## Особенно подробно зафиксируем Embeddings

Здесь я полностью согласен с твоим документом.

Нужно установить **фактическую цепочку**, а не писать общие слова:

```text
Regulatory PDF
      ↓
parsed document
      ↓
structured elements
      ↓
chunks
      ↓
embedding_text
      ↓
Embedding Model
      ↓
vector
      ↓
FAISS
```

И обязательно ответить:

```text
Какая модель?
Какой размер vector?
Что именно embedding'им?
Как формируется embedding_text?
Какой preprocessing?
Какие metadata?
Где хранится vector?
Как связаны vector ↔ chunk?
Как выполняется поиск?
```

И отдельным пунктом:

> **Embedding проектной документации сейчас используется или нет?**

Это принципиальный архитектурный вопрос, который нельзя оставлять предположением.

---

## RAG также опишем по стадиям

Не:

> «У нас есть RAG».

А:

```text
QUERY
  ↓
QUERY PROCESSING
  ↓
QUERY EMBEDDING
  ↓
RETRIEVAL
  ↓
CANDIDATES
  ↓
FILTERING
  ↓
RANKING
  ↓
CONTEXT CONSTRUCTION
  ↓
PROMPT
  ↓
LLM
  ↓
RESPONSE
  ↓
VALIDATION
  ↓
EVIDENCE
```

И возле **каждого блока** будет написано:

```text
CURRENT
```

или

```text
PLANNED
```

или

```text
LEGACY
```

Это, на мой взгляд, одно из самых важных правил всей документации.

Мы не должны через год открыть Guide и принять предполагаемую архитектуру за уже реализованную.

---

# Отдельно зафиксируем границу RAG и Training

Это обязательно.

```text
Knowledge
    ↓
RAG
    ↓
LLM
```

не является:

```text
Training LLM
```

Текущая система — это:

```text
LLM
+
Knowledge Base
+
Embeddings
+
Retrieval
+
Skills
+
Validation
=
Project Expert AI
```

А уже в будущем отдельно:

```text
Fine-tuning
LoRA
Instruction tuning
Reranker
Specialized classifiers
OCR models
Formula models
Layout models
```

Это будут **улучшения архитектуры**, а не описание текущего состояния.

---

# Проверку документации тоже нужно сохранить именно в таком виде

```text
POST /api/checks/{document_id}
          ↓
       first pass
          ↓
     visual analysis
          ↓
        Skill
          ↓
 normative routing
          ↓
      RAG retrieval
          ↓
 normative requirement
          ↓
     LLM analysis
          ↓
 deterministic validation
          ↓
       findings
          ↓
        report
```

И обязательно сохранить в Guide наше недавнее архитектурное решение:

```text
max_pages
```

и:

```text
check_scope.limited
```

при этом:

```text
total_pages = полное количество страниц PDF
```

даже если тестовый запуск ограничен, например:

```text
max_pages = 10
```

То есть:

```text
document:
    total_pages = 187

check:
    processed_pages = 10
    check_scope.limited = true
```

Это именно тот тип решения, который действительно нужно сохранять в архитектурной документации.

---

# Evaluation я предлагаю сделать полноценной частью системы

Твоя схема:

```text
SKILL
   ↓
REFERENCE
   ↓
TEST CASE
   ↓
MODEL
   ↓
COMPARISON
   ↓
SCORE
```

очень хорошая.

Я бы её оставил практически без изменений.

И дальше:

```text
Project Expert AI Benchmark
```

с возможностью сравнивать:

```text
Model
RAG version
Chunking version
Embedding model
Skill version
```

и получать:

```text
Accuracy
Precision
Recall
Citation accuracy
Hallucination rate
False positive
False negative
```

То есть мы постепенно превращаем разработку из:

> «мне кажется, новая версия работает лучше»

в:

> «на benchmark из N тестов новая версия повысила X с 78% до 91%».

---

# Админская страница

Тоже согласен с названием:

**AI Evaluation & Training Administration**

а не просто «Обучение модели».

Потому что архитектурно у нас будут три разных понятия:

```text
KNOWLEDGE
Что система знает

SKILL
Что она должна проверять

EVALUATION
Насколько хорошо она это делает
```

И только позднее:

```text
TRAINING
Как непосредственно изменяем параметры модели
```

Предлагаемая структура:

```text
/admin/ai

Models
Knowledge
Skills
References
Test Cases
Runs
Results
Logs
Benchmark
```

---

# `improvements` тоже фиксируем отдельно

Здесь особенно важно не превратить папку в обычный backlog.

Каждая идея должна иметь жизненный цикл:

```text
IDEA
 ↓
ANALYZED
 ↓
PLANNED
 ↓
IN PROGRESS
 ↓
IMPLEMENTED
 ↓
TESTED
 ↓
ACCEPTED
```

Например:

```text
improvements/
└── v0.1/
    └── gramax.md
```

И внутри:

```text
Source
Problem
Current Project Approach
External Approach
What May Be Useful
Applicability
Proposed Implementation
Risks
Expected Benefit
Status
```

То есть статья Gramax становится **инженерным предложением**, а не просто ссылкой на интересную статью. Это соответствует твоему исходному замыслу. fileciteturn40file0L19-L20

---

# И главное — связываем три контура

Я предлагаю оставить эту концепцию как фундамент всей дальнейшей разработки:

```text
                 PROJECT EXPERT AI
                         │
          ┌──────────────┼──────────────┐
          ↓              ↓              ↓
     ARCHITECTURE   IMPROVEMENTS     TESTING
          │              │              │
       как есть      что изменить    как проверить
          │              │              │
          └──────────────┼──────────────┘
                         ↓
                    GITHUB HISTORY
                         ↓
                  VERSIONED SYSTEM
```

И каждый существенный этап развития:

```text
Problem
   ↓
Improvement
   ↓
Implementation
   ↓
Commit
   ↓
Test
   ↓
Benchmark
   ↓
Result
   ↓
New version
```

Именно эта цепочка, на мой взгляд, должна стать **главным инженерным принципом Project Expert AI**. fileciteturn40file0L20-L20

---

## Поэтому сейчас я предлагаю ничего не коммитить

На этом этапе мы **согласовываем структуру и содержание**, как ты и предложил.

Если ты скажешь **«да»**, следующим шагом я:

1. возьму согласованную структуру;
2. сформирую **`Architecture & Implementation Guide v1.0`**;
3. наполню его **только фактическим состоянием кода**, которое мы установили аудитом;
4. явно разделю `CURRENT / LEGACY / PLANNED`;
5. включу Embeddings, RAG, Knowledge Base, Skills, Checking Pipeline, `max_pages`, `check_scope.limited`, evaluation и versioning;
6. отдельно подготовлю структуру `improvements`;
7. и **одним отдельным Git-коммитом** внесу согласованную документацию в репозиторий.

Пока **никаких изменений в GitHub не делаю**.

---

## Пользователь

Да

---

## Ассистент

Готово. Я сформировал и записал в GitHub **Architecture & Implementation Guide v1.0** по согласованной структуре.

### Что добавлено

```text
docs/
├── architecture/
│   ├── README.md
│   └── ARCHITECTURE_IMPLEMENTATION_GUIDE_v1.0.md
│
├── improvements/
│   ├── README.md
│   ├── ROADMAP.md
│   └── v0.1/
│       └── gramax.md
│
└── testing/
    └── README.md
```

Главный документ фиксирует:

- фактическую архитектуру Project Expert AI;
- нормативный pipeline;
- chunking;
- embeddings;
- FAISS;
- текущий RAG;
- lexical/formula re-ranking;
- Skill;
- Vision;
- нормативный routing;
- extraction нормативного требования;
- deterministic numeric comparison;
- audit finding и evidence;
- version-aware knowledge base;
- LM Studio и разделение Embedding/Chat/Vision;
- `CURRENT / LEGACY / EXPERIMENTAL / PLANNED`;
- технический долг;
- целевую систему AI Evaluation & Benchmark;
- будущую структуру `/admin/ai`;
- жизненный цикл improvements;
- Gramax как отдельное improvement, а не часть текущей архитектуры.

Особенно важно: я **не стал выдавать предполагаемые вещи за реализованные**. Например, BM25, cross-encoder reranker, Graph-RAG, benchmark administration и fine-tuning отмечены как будущие/экспериментальные.

Также зафиксировал обнаруженную проблему `ContextBuilder`: там пока присутствует hard-coded контекст `СП 30.13330.2020`, что теперь официально отражено как technical debt.

Embedding-модель подтверждена непосредственно по коду: `text-embedding-nomic-embed-text-v1.5` через LM Studio API. fileciteturn43file0L2-L5  
Canonical chunking также зафиксирован по текущему `DocumentChunkBuilder`, включая `text` и `formula_context`. fileciteturn44file0L2-L5  
Текущий Retriever действительно объединяет FAISS, lexical и formula scoring. fileciteturn45file0L2-L5  
Audit retrieval уже реализует routing → scoped retrieval → value relevance. fileciteturn53file0L2-L5

### Git

Сделан **один атомарный коммит**, как мы и планировали:

`10f6da0` — `docs: add Architecture & Implementation Guide v1.0`

Изменения уже находятся в `main`.

Это теперь наша **архитектурная точка отсчёта v1.0**. Следующие изменения можно будет уже оформлять как:

**Problem → Improvement → Implementation → Test → Benchmark → Result → Architecture version.**

Следующий логичный этап — перейти от документации к **реализации AI Evaluation / Benchmark и административного слоя**, но уже опираясь на зафиксированную v1.0 архитектуру.

---

## Пользователь

в vs code нужно делать команду git pull --ff-only?

---

## Ассистент

Да, **если у тебя в VS Code локальная копия репозитория**, а я только что добавил изменения непосредственно в GitHub, то сейчас нужно подтянуть их:

```bash
git pull --ff-only
```

Это как раз правильный вариант.

### Почему именно `--ff-only`

Он говорит Git:

> «Забери изменения с GitHub, но только если мою локальную ветку можно просто передвинуть вперёд, без создания merge-коммита».

То есть безопаснее, чем обычный:

```bash
git pull
```

### Что сделать сейчас

В терминале VS Code, находясь в:

```text
D:\Projects\VKS_Expert_AI
```

выполни:

```bash
git status
```

Если рабочее дерево чистое, затем:

```bash
git pull --ff-only
```

После этого можно проверить:

```bash
git log --oneline -5
```

В последних коммитах должен появиться:

```text
10f6da0 docs: add Architecture & Implementation Guide v1.0
```

**Код проекта при этом не изменяется** — мы подтягиваем только документацию, которую я добавил в отдельном коммите.

Если `git status` покажет незакоммиченные изменения, **не делай пока `pull`** — пришли мне вывод, и я скажу, как безопасно продолжить.

---

