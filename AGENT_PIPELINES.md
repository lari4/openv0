# Agent Pipelines Documentation

## Обзор

OpenV0 использует многопроходную архитектуру (multipass architecture) для генерации UI компонентов. Система разбивает сложную задачу на 8 последовательных этапов (passes), каждый из которых выполняет специализированную функцию.

**Основной принцип**: Каждый pass читает данные из предыдущих этапов через объект `pipeline.stages[]` и добавляет свои результаты, создавая аккумулятивное состояние пайплайна.

**Расположение**: `/server/modules/multipass/`

---

## Архитектура Multipass System

### Orchestrator Structure

```javascript
execution_multipass = {
  passes: {
    [passName]: { index, response }  // Порядок и результаты выполнения
  },
  stages: {
    [stageType]: { success, data }   // Аккумулированные данные по типам
  }
}
```

### Stage Types (Типы этапов)

| Stage Type | Описание | Создается в Pass |
|------------|----------|------------------|
| `component-design-task` | Дизайн компонента (имя, описание, иконки, библиотеки) | design-component-* |
| `component-design-context` | RAG примеры библиотек и иконок | build-component-generation-context |
| `component-code` | Сгенерированный код компонента | generate-component-* |
| `component-validation-check` | Результаты валидации | validate-check-generated-component |
| `component-validation-fix` | Исправленный код | validate-fix-generated-component |
| `component-postprocessed` | Постобработанный код | postprocess-generated-component |
| `component-stored` | Результат сохранения в БД | store-component |
| `component-exported` | Результат экспорта в файл | export-component |

---

## Три Основных Пайплайна

OpenV0 поддерживает 3 пайплайна через API endpoints:

1. **Pipeline 1**: `componentNew_description` - Новый компонент из текстового описания
   - Entry: `POST /components/new/description`

2. **Pipeline 2**: `componentNew_json` - Новый компонент из JSON объекта
   - Entry: `POST /components/new/json`

3. **Pipeline 3**: `componentIterate_description` - Итерация существующего компонента
   - Entry: `POST /components/iterate/description`

---

## Pipeline 1: New Component from Description

### Описание
Генерация нового компонента на основе текстового описания от пользователя. Наиболее часто используемый пайплайн.

### API Entry Point
```http
POST /components/new/description
Content-Type: application/json

{
  "description": "A user profile card with avatar and bio",
  "framework": "react",  // "react" | "next" | "svelte"
  "components": "shadcn", // UI library
  "icons": "lucide"       // Icon library
}
```

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│ USER INPUT                                                          │
│ description: "A user profile card with avatar and bio"             │
│ framework: "react"                                                  │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
╔═════════════════════════════════════════════════════════════════════╗
║ STAGE 1: DESIGN (LLM Call #1)                                      ║
║ Pass: design-component-new-from-description                        ║
╚═════════════════════════════════════════════════════════════════════╝
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ ПРОМПТЫ ИСПОЛЬЗУЕМЫЕ:                                               │
│ • System Prompt: Design Component (New from Description) 2.1       │
│ • Library Components Context 2.2                                    │
│ • User Prompt: Design Instructions 2.3                             │
│                                                                     │
│ LLM TASK: OpenAI Function Calling                                  │
│ Function: design_new_component_api                                 │
│ Schema: Component Design Schema (5.1)                              │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ ДАННЫЕ ГЕНЕРИРУЕМЫЕ LLM:                                            │
│ {                                                                   │
│   new_component_name: "UserProfileCard_aB3Xy",                     │
│   new_component_description: "A profile card component...",        │
│   new_component_icons_elements: {                                  │
│     does_new_component_need_icons_elements: true,                  │
│     if_so_what_new_component_icons_elements_are_needed:            │
│       ["User", "Mail", "MapPin"]                                   │
│   },                                                                │
│   use_library_components: [                                        │
│     {                                                               │
│       library_component_name: "Card",                              │
│       library_component_usage_reason: "Container for profile"      │
│     },                                                              │
│     {                                                               │
│       library_component_name: "Avatar",                            │
│       library_component_usage_reason: "Display user photo"         │
│     }                                                               │
│   ]                                                                 │
│ }                                                                   │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ ДАННЫЕ В pipeline.stages["component-design-task"]:                 │
│ {                                                                   │
│   success: true,                                                    │
│   data: {                                                           │
│     name: "UserProfileCard_aB3Xy",                                 │
│     description: {                                                  │
│       user: "A user profile card with avatar and bio",             │
│       llm: "A profile card component displaying..."                │
│     },                                                              │
│     icons: ["User", "Mail", "MapPin"],                             │
│     components: [                                                   │
│       { name: "Card", usage: "Container for profile" },            │
│       { name: "Avatar", usage: "Display user photo" }              │
│     ]                                                               │
│   }                                                                 │
│ }                                                                   │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
╔═════════════════════════════════════════════════════════════════════╗
║ STAGE 2: CONTEXT BUILDING (RAG - No LLM)                           ║
║ Pass: build-component-generation-context                           ║
╚═════════════════════════════════════════════════════════════════════╝
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ ВХОД:                                                               │
│ • pipeline.stages["component-design-task"]                         │
│   → components: ["Card", "Avatar"]                                 │
│   → icons: ["User", "Mail", "MapPin"]                              │
│                                                                     │
│ ПРОЦЕСС:                                                            │
│ 1. Читает /library/components/react/shadcn/dump.json              │
│ 2. Извлекает документацию для Card и Avatar:                      │
│    • Import statements                                             │
│    • Usage examples                                                │
│    • Full code examples (token-limited)                            │
│ 3. Читает /library/icons/lucide/metadata.json                     │
│ 4. Извлекает доступные иконки: User, Mail, MapPin                 │
│                                                                     │
│ TOKEN MANAGEMENT:                                                   │
│ • Лимит на компонент: 600 токенов (configurable)                  │
│ • Случайный выбор примеров до достижения лимита                   │
│ • Использует tiktoken (cl100k_base encoding)                      │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ ДАННЫЕ В pipeline.stages["component-design-context"]:              │
│ {                                                                   │
│   success: true,                                                    │
│   data: [                                                           │
│     {                                                               │
│       role: "user",                                                 │
│       content: `Library components can be used...                  │
│         Suggested library component (1/2): Card                    │
│         Suggested usage: Container for profile                     │
│                                                                     │
│         # Card can be imported like this:                          │
│         \`\`\`tsx                                                      │
│         import { Card } from "@/components/ui/card"                │
│         \`\`\`                                                         │
│                                                                     │
│         # examples of how Card can be used:                        │
│         \`\`\`tsx                                                      │
│         <Card><CardHeader>...</CardHeader></Card>                  │
│         \`\`\`                                                         │
│                                                                     │
│         # full code examples:                                      │
│         \`\`\`tsx                                                      │
│         [полный пример компонента]                                 │
│         \`\`\`                                                         │
│       `                                                             │
│     },                                                              │
│     {                                                               │
│       role: "user",                                                 │
│       content: `[аналогично для Avatar]`                           │
│     },                                                              │
│     {                                                               │
│       role: "user",                                                 │
│       content: `Icon elements can optionally be used...            │
│         # example: importing icons                                 │
│         \`\`\`tsx                                                      │
│         import { User, Mail, MapPin } from "lucide-react";         │
│         \`\`\`                                                         │
│         # example: using an icon                                   │
│         \`\`\`tsx                                                      │
│         <User className="h-4 w-4" />                               │
│         \`\`\`                                                         │
│         Available icons: User, Mail, MapPin                        │
│       `                                                             │
│     }                                                               │
│   ]                                                                 │
│ }                                                                   │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
╔═════════════════════════════════════════════════════════════════════╗
║ STAGE 3: CODE GENERATION (LLM Call #2)                             ║
║ Pass: generate-component-new                                       ║
╚═════════════════════════════════════════════════════════════════════╝
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ ПРОМПТЫ ИСПОЛЬЗУЕМЫЕ:                                               │
│ • System Prompt: Generate Component (New) 1.1                      │
│ • Context Messages: pipeline.stages["component-design-context"]    │
│   (все RAG примеры вставляются как user messages)                  │
│ • User Prompt: Generate Component Instructions 1.2                 │
│                                                                     │
│ ВХОД В LLM:                                                         │
│ messages = [                                                        │
│   { role: "system", content: "You are an expert..." },             │
│   ...component_design_context,  // RAG примеры                     │
│   { role: "user", content: "COMPONENT NAME: UserProfileCard..."    │
│     "COMPONENT DESCRIPTION: ..."                                    │
│     "Write the full code..." }                                      │
│ ]                                                                   │
│                                                                     │
│ LLM CONSTRAINTS:                                                    │
│ • Tailwind classes only (no external CSS)                          │
│ • No dynamic data/props (static placeholders)                      │
│ • Only approved imports                                            │
│ • Default export (React/Next)                                      │
│ • "use client" directive                                           │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ ДАННЫЕ ГЕНЕРИРУЕМЫЕ LLM (streamed):                                 │
│ \`\`\`tsx                                                              │
│ "use client";                                                       │
│                                                                     │
│ import { Card, CardHeader, CardContent } from "@/components/ui...";│
│ import { Avatar, AvatarImage, AvatarFallback } from "@/components/ │
│ import { User, Mail, MapPin } from "lucide-react";                 │
│                                                                     │
│ export default function UserProfileCard_aB3Xy() {                  │
│   return (                                                          │
│     <Card className="w-full max-w-md">                             │
│       <CardHeader>                                                  │
│         <Avatar>                                                    │
│           <AvatarImage src="/placeholder.jpg" />                   │
│           <AvatarFallback>JD</AvatarFallback>                      │
│         </Avatar>                                                   │
│       </CardHeader>                                                 │
│       <CardContent>                                                 │
│         <h3 className="text-lg font-semibold">John Doe</h3>        │
│         <div className="flex items-center gap-2 text-sm...">       │
│           <Mail className="h-4 w-4" />                             │
│           john@example.com                                          │
│         </div>                                                      │
│         <div className="flex items-center gap-2 text-sm...">       │
│           <MapPin className="h-4 w-4" />                           │
│           San Francisco, CA                                         │
│         </div>                                                      │
│       </CardContent>                                                │
│     </Card>                                                         │
│   );                                                                │
│ }                                                                   │
│ \`\`\`                                                                │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ CODE EXTRACTION:                                                    │
│ • Извлечение кода из ```tsx блоков                                 │
│ • Удаление текста вне блоков кода                                  │
│                                                                     │
│ ДАННЫЕ В pipeline.stages["component-code"]:                        │
│ {                                                                   │
│   success: true,                                                    │
│   data: "[полный код компонента как строка]"                       │
│ }                                                                   │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
╔═════════════════════════════════════════════════════════════════════╗
║ STAGE 4: VALIDATION CHECK (Static Analysis - No LLM)               ║
║ Pass: validate-check-generated-component                           ║
╚═════════════════════════════════════════════════════════════════════╝
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ ВХОД: pipeline.stages["component-code"]                            │
│                                                                     │
│ ВАЛИДАЦИОННЫЕ ПРОВЕРКИ:                                             │
│ 1. Import Cleanup (import-fixer)                                   │
│    • Удаление неиспользуемых импортов                              │
│                                                                     │
│ 2. "use client" Directive (React/Next only)                        │
│    • Добавление если отсутствует                                   │
│                                                                     │
│ 3. Svelte Conversion (Svelte only)                                 │
│    • Конвертация псевдо-React кода в Svelte                        │
│                                                                     │
│ 4. Syntax Check (Babel AST parse для React/Next)                   │
│    • Парсинг кода через @babel/parser                              │
│    • Проверка синтаксических ошибок                                │
│    • ERROR TYPE: "bad-syntax"                                      │
│                                                                     │
│ 5. Missing Imports Check                                           │
│    • Анализ AST для поиска JSX элементов                           │
│    • Проверка что все используемые компоненты импортированы        │
│    • ERROR TYPE: "missing-imports"                                 │
│                                                                     │
│ 6. Illegal Imports Check                                           │
│    • Проверка импортов против whitelist:                           │
│      - General: axios, zod, date-fns                               │
│      - Framework: react, next, formik, yup (React/Next)            │
│      - Components: из library metadata                             │
│      - Icons: из icons metadata                                    │
│    • ERROR TYPE: "illegal-imports"                                 │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ СЦЕНАРИЙ A: Все проверки пройдены                                  │
│ pipeline.stages["component-validation-check"]:                     │
│ {                                                                   │
│   success: true,                                                    │
│   data: {                                                           │
│     code: "[cleaned code]",                                         │
│     validation_errors: []                                           │
│   }                                                                 │
│ }                                                                   │
│                                                                     │
│ → Переход к STAGE 5 (Fix pass пропускается)                        │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ СЦЕНАРИЙ B: Обнаружены ошибки                                      │
│ pipeline.stages["component-validation-check"]:                     │
│ {                                                                   │
│   success: false,                                                   │
│   data: {                                                           │
│     code: "[code with errors]",                                     │
│     validation_errors: [                                            │
│       {                                                             │
│         error: "missing-imports",                                   │
│         data: {                                                     │
│           component_used_nodes: ["Button", "Input"],                │
│           component_imports: [...]                                  │
│         }                                                            │
│       },                                                             │
│       {                                                             │
│         error: "illegal-imports",                                   │
│         data: {                                                     │
│           component_imports: [                                      │
│             { from: "some-package", imported: ["Foo"] }             │
│           ]                                                          │
│         }                                                            │
│       }                                                              │
│     ]                                                                │
│   }                                                                  │
│ }                                                                    │
│                                                                     │
│ → Переход к STAGE 5 для исправления                                │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
╔═════════════════════════════════════════════════════════════════════╗
║ STAGE 5: VALIDATION FIX (LLM Call #3 - conditional)                ║
║ Pass: validate-fix-generated-component                             ║
╚═════════════════════════════════════════════════════════════════════╝
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ УСЛОВИЕ: Запускается только если success: false в Stage 4          │
│                                                                     │
│ ПРОМПТЫ ИСПОЛЬЗУЕМЫЕ:                                               │
│ • System Prompt: Validate Fix Component 3.1                        │
│ • Error Context Messages: для каждой ошибки (3.5)                  │
│   - Bad Syntax format (3.2)                                         │
│   - Missing Imports format (3.3)                                    │
│   - Illegal Imports format (3.4)                                    │
│ • User Prompt: Fix Instructions 3.6                                │
│                                                                     │
│ ВХОД В LLM:                                                         │
│ messages = [                                                        │
│   { role: "system", content: "You are an expert at fixing..." },   │
│   { role: "user", content: "# Component Error (1/2)                │
│     ## error type: Missing Imports                                  │
│     ## error details: Components used without import: Button..."    │
│     ## suggested fixes: either remove or rewrite..." },             │
│   { role: "user", content: "# Component Error (2/2)                │
│     ## error type: Illegal Imports                                  │
│     ## error details: non-allowed import: some-package..."          │
│     ## suggested fixes: remove all non-allowed imports..." },       │
│   { role: "user", content: "Current code which has errors:         │
│     \`\`\`tsx [код с ошибками] \`\`\`                                   │
│     Rewrite the full code to fix..." }                              │
│ ]                                                                   │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ ДАННЫЕ ГЕНЕРИРУЕМЫЕ LLM (streamed):                                 │
│ Исправленный код компонента без ошибок                              │
│                                                                     │
│ ПОВТОРНАЯ ВАЛИДАЦИЯ:                                                │
│ • Исправленный код проверяется заново через validate() метод       │
│ • Если успешно - код сохраняется                                   │
│ • Если снова ошибки - возвращается success: false                  │
│                                                                     │
│ pipeline.stages["component-validation-fix"]:                       │
│ {                                                                   │
│   success: true,                                                    │
│   data: {                                                           │
│     code: "[исправленный и валидированный код]"                    │
│   }                                                                 │
│ }                                                                   │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
╔═════════════════════════════════════════════════════════════════════╗
║ STAGE 6: POSTPROCESSING (No LLM)                                   ║
║ Pass: postprocess-generated-component                              ║
╚═════════════════════════════════════════════════════════════════════╝
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ ВХОД: Финальный код из Stage 5 или Stage 4                         │
│                                                                     │
│ ТЕКУЩАЯ РЕАЛИЗАЦИЯ:                                                 │
│ • Placeholder для будущих улучшений                                │
│ • Пока просто пропускает код дальше                                │
│                                                                     │
│ ПОТЕНЦИАЛЬНЫЕ УЛУЧШЕНИЯ:                                            │
│ • Форматирование кода (prettier)                                   │
│ • Оптимизация импортов                                             │
│ • Добавление комментариев                                          │
│ • Lint fixes                                                        │
│                                                                     │
│ pipeline.stages["component-postprocessed"]:                        │
│ {                                                                   │
│   success: true,                                                    │
│   data: {                                                           │
│     code: "[финальный код]"                                        │
│   }                                                                 │
│ }                                                                   │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
╔═════════════════════════════════════════════════════════════════════╗
║ STAGE 7: DATABASE STORAGE (No LLM)                                 ║
║ Pass: store-component                                               ║
╚═════════════════════════════════════════════════════════════════════╝
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ ВХОД:                                                               │
│ • pipeline.stages["component-design-task"] (metadata)              │
│ • pipeline.stages["component-postprocessed"] (code)                │
│                                                                     │
│ DATABASE: SQLite (/server/data/database.db)                        │
│ TABLE: components                                                   │
│                                                                     │
│ COLUMNS:                                                            │
│ • name VARCHAR(255) PRIMARY KEY                                     │
│ • description TEXT                                                  │
│ • code TEXT                                                         │
│ • framework VARCHAR(50)                                             │
│ • timestamp DATETIME                                                │
│                                                                     │
│ SQL OPERATION:                                                      │
│ INSERT OR REPLACE INTO components                                   │
│ (name, description, code, framework, timestamp)                     │
│ VALUES (?, ?, ?, ?, ?)                                              │
│                                                                     │
│ pipeline.stages["component-stored"]:                               │
│ {                                                                   │
│   success: true,                                                    │
│   data: {                                                           │
│     name: "UserProfileCard_aB3Xy",                                 │
│     stored_at: "2025-01-15T10:30:00Z"                              │
│   }                                                                 │
│ }                                                                   │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
╔═════════════════════════════════════════════════════════════════════╗
║ STAGE 8: FILESYSTEM EXPORT (No LLM)                                ║
║ Pass: export-component                                              ║
╚═════════════════════════════════════════════════════════════════════╝
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ ВХОД:                                                               │
│ • pipeline.stages["component-design-task"] (name, framework)       │
│ • pipeline.stages["component-postprocessed"] (code)                │
│                                                                     │
│ EXPORT PATHS (framework-specific):                                 │
│                                                                     │
│ React/Next:                                                         │
│ • Path: /webapp_[framework]/src/components/openv0_generated/       │
│ • File: UserProfileCard_aB3Xy.tsx                                  │
│                                                                     │
│ Svelte:                                                             │
│ • Path: /webapp_svelte/src/lib/openv0_generated/                  │
│ • File: UserProfileCard_aB3Xy.svelte                               │
│                                                                     │
│ FILE OPERATION:                                                     │
│ fs.writeFileSync(filePath, code, 'utf8')                           │
│                                                                     │
│ pipeline.stages["component-exported"]:                             │
│ {                                                                   │
│   success: true,                                                    │
│   data: {                                                           │
│     name: "UserProfileCard_aB3Xy",                                 │
│     path: "/webapp_react/src/components/openv0_generated/User...   │
│     extension: "tsx"                                                │
│   }                                                                 │
│ }                                                                   │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ FINAL RESPONSE TO CLIENT:                                          │
│ {                                                                   │
│   success: true,                                                    │
│   component: {                                                      │
│     name: "UserProfileCard_aB3Xy",                                 │
│     description: "A profile card component displaying...",         │
│     code: "[full code]",                                            │
│     path: "/src/components/openv0_generated/UserProfileCard..."    │
│   },                                                                │
│   pipeline: {                                                       │
│     passes: { /* execution details */ },                           │
│     stages: { /* all stage results */ }                            │
│   }                                                                 │
│ }                                                                   │
└─────────────────────────────────────────────────────────────────────┘
```

### Связь с промптами (PROMPTS_DOCUMENTATION.md)

| Stage | Prompts Used | Reference |
|-------|--------------|-----------|
| Design | System: 2.1, Context: 2.2, User: 2.3 | Group 2 - Component Design |
| Context | RAG templates: 4.1, 4.2 | Group 4 - Context Building |
| Generation | System: 1.1, User: 1.2 | Group 1 - Component Generation |
| Validation Fix | System: 3.1, Errors: 3.2-3.4, User: 3.6 | Group 3 - Error Fixing |

### Потенциальные пути выполнения

**Happy Path (без ошибок):**
```
Design → Context → Generation → Validation ✓ → Postprocess → Store → Export
3 LLM calls: Design, Generation
```

**With Errors Path (с исправлением):**
```
Design → Context → Generation → Validation ✗ → Fix → Validation ✓ → Postprocess → Store → Export
4 LLM calls: Design, Generation, Fix
```

---

## Pipeline 2: New Component from JSON

### Описание
Генерация нового компонента на основе JSON объекта. Полезно для создания компонентов на основе API ответов, схем данных или структурированных объектов.

### API Entry Point
```http
POST /components/new/json
Content-Type: application/json

{
  "json": {
    "user": {
      "id": 123,
      "name": "John Doe",
      "email": "john@example.com",
      "avatar": "https://...",
      "bio": "Software engineer...",
      "location": "San Francisco"
    }
  },
  "framework": "react",
  "components": "shadcn",
  "icons": "lucide"
}
```

**Альтернативно (JSON как строка):**
```json
{
  "json": "{\"user\":{\"id\":123,...}}",
  "framework": "react",
  ...
}
```

### Отличия от Pipeline 1

Pipeline 2 идентичен Pipeline 1, **за исключением Stage 1 (Design)**:

| Аспект | Pipeline 1 (Description) | Pipeline 2 (JSON) |
|--------|--------------------------|-------------------|
| **Pass** | design-component-new-from-description | design-component-new-from-json |
| **Input** | `req.query.description` (текст) | `req.query.json` (объект или строка) |
| **System Prompt** | 2.1 Design from Description | 2.4 Design from JSON |
| **User Prompt** | 2.3 Simple text instruction | 2.6 Analytical JSON instruction |
| **LLM Task** | Interpret text description | Analyze JSON structure and infer component purpose |

### Pipeline Flow (сокращенно)

```
┌─────────────────────────────────────────────────────────────────────┐
│ USER INPUT                                                          │
│ json: { user: { id, name, email, avatar, bio, location } }         │
│ framework: "react"                                                  │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
╔═════════════════════════════════════════════════════════════════════╗
║ STAGE 1: DESIGN (LLM Call #1) - ОТЛИЧАЕТСЯ ОТ PIPELINE 1          ║
║ Pass: design-component-new-from-json                               ║
╚═════════════════════════════════════════════════════════════════════╝
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ ПРОМПТЫ ИСПОЛЬЗУЕМЫЕ:                                               │
│ • System Prompt: Design Component (New from JSON) 2.4              │
│ • Library Components Context 2.5 (идентичен 2.2)                   │
│ • User Prompt: Design from JSON 2.6                                │
│                                                                     │
│ ОСОБЕННОСТЬ ПРОМПТА 2.6:                                            │
│ "- The provided user query is an object on which the web           │
│    component is based                                               │
│  - Look at the provided data, be creative and insightful,          │
│    and identify what would be the purpose of the web component     │
│  - Your task is to be highly creative, analytical and insightful   │
│  - Take a deep breathe, and think of a web component that would    │
│    be relevant to provided object"                                  │
│                                                                     │
│ LLM АНАЛИЗ JSON:                                                    │
│ {                                                                   │
│   "user": {                                                         │
│     "id": 123,                                                      │
│     "name": "John Doe",                                             │
│     "email": "john@example.com",                                    │
│     "avatar": "https://...",                                        │
│     "bio": "Software engineer...",                                  │
│     "location": "San Francisco"                                     │
│   }                                                                 │
│ }                                                                   │
│                                                                     │
│ LLM УМОЗАКЛЮЧЕНИЕ:                                                  │
│ • Объект содержит user данные                                      │
│ • Есть avatar URL → нужен Avatar компонент                         │
│ • Есть email и location → нужны иконки Mail, MapPin                │
│ • Структура подходит для profile card                              │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ ДАННЫЕ ГЕНЕРИРУЕМЫЕ LLM:                                            │
│ {                                                                   │
│   new_component_name: "UserProfileCard_xY9Az",                     │
│   new_component_description: "A user profile card component that   │
│     displays user information including avatar, name, email, bio,  │
│     and location based on the provided user data structure",       │
│   new_component_icons_elements: {                                  │
│     does_new_component_need_icons_elements: true,                  │
│     if_so_what_new_component_icons_elements_are_needed:            │
│       ["User", "Mail", "MapPin", "Info"]                           │
│   },                                                                │
│   use_library_components: [                                        │
│     {                                                               │
│       library_component_name: "Card",                              │
│       library_component_usage_reason: "Main container for profile" │
│     },                                                              │
│     {                                                               │
│       library_component_name: "Avatar",                            │
│       library_component_usage_reason: "Display user avatar image"  │
│     },                                                              │
│     {                                                               │
│       library_component_name: "Badge",                             │
│       library_component_usage_reason: "Display user ID or status"  │
│     }                                                               │
│   ]                                                                 │
│ }                                                                   │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ STAGES 2-8: ИДЕНТИЧНЫ PIPELINE 1                                   │
│                                                                     │
│ Stage 2: build-component-generation-context                        │
│ Stage 3: generate-component-new                                    │
│ Stage 4: validate-check-generated-component                        │
│ Stage 5: validate-fix-generated-component (conditional)            │
│ Stage 6: postprocess-generated-component                           │
│ Stage 7: store-component                                            │
│ Stage 8: export-component                                           │
└─────────────────────────────────────────────────────────────────────┘
```

### Особенности JSON Pipeline

**1. Креативная интерпретация данных**
- LLM анализирует структуру JSON и определяет назначение компонента
- Более аналитический подход по сравнению с текстовым описанием
- LLM самостоятельно выводит что именно нужно отобразить

**2. Автоматическое определение UI элементов**
- Наличие URL полей → Avatar/Image компоненты
- Email/phone поля → соответствующие иконки
- Числовые данные → Badge/Counter компоненты
- Даты → DatePicker/Calendar компоненты

**3. Use Cases**
- Генерация компонентов из API responses
- Создание display компонентов для data models
- Быстрое прототипирование UI на основе backend schemas
- Визуализация структур данных

**4. Пример реального использования**

```javascript
// Frontend code
const apiResponse = await fetch('/api/user/123').then(r => r.json());

// Generate component from API response
const result = await fetch('/components/new/json', {
  method: 'POST',
  body: JSON.stringify({
    json: apiResponse,
    framework: 'react',
    components: 'shadcn',
    icons: 'lucide'
  })
});

// Use generated component
import UserProfileCard_xY9Az from '@/components/openv0_generated/UserProfileCard_xY9Az';
```

### Сравнение с Pipeline 1

**Когда использовать Pipeline 1 (Description):**
- Есть четкое текстовое описание желаемого UI
- Нужен кастомный дизайн с специфическими требованиями
- Компонент не основан на конкретной структуре данных

**Когда использовать Pipeline 2 (JSON):**
- Есть существующая структура данных из API
- Нужен display компонент для data model
- Хотите чтобы LLM проанализировал данные и предложил подходящий UI
- Быстрое прототипирование без написания описаний

### Связь с промптами (PROMPTS_DOCUMENTATION.md)

| Stage | Prompts Used | Reference |
|-------|--------------|-----------|
| Design | System: 2.4, Context: 2.5, User: 2.6 | Group 2 - Component Design (JSON) |
| Context-Generation | Идентичны Pipeline 1 | Groups 4, 1, 3 |

---

## Pipeline 3: Iterate Component (Update Existing)

### Описание
Итерация (обновление) существующего компонента на основе текстового описания изменений. Позволяет модифицировать ранее сгенерированные компоненты без создания новых.

### API Entry Point
```http
POST /components/iterate/description
Content-Type: application/json

{
  "description": "Make the text larger and add a delete button",
  "component": {
    "name": "UserProfileCard_aB3Xy",
    "description": "A user profile card with avatar and bio",
    "code": "export default function UserProfileCard_aB3Xy() { ... }"
  },
  "framework": "react",
  "components": "shadcn",
  "icons": "lucide"
}
```

### Ключевые отличия от Pipelines 1 & 2

| Аспект | Pipelines 1 & 2 (New) | Pipeline 3 (Iterate) |
|--------|----------------------|---------------------|
| **Design Pass** | design-component-**new**-from-description | design-component-**iteration**-from-description |
| **Generation Pass** | generate-component-**new** | generate-component-**iteration** |
| **Input Required** | description или json | description + **existing component** |
| **Component Name** | Генерируется новое имя с UID | **Сохраняется** существующее имя |
| **System Prompt** | "write a new component" | "write a new **update** for the provided component" |
| **Context** | Описание задачи | Описание + **текущий код** компонента |

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│ USER INPUT                                                          │
│ description: "Make the text larger and add a delete button"        │
│ component: {                                                        │
│   name: "UserProfileCard_aB3Xy",                                   │
│   description: "A user profile card with avatar and bio",          │
│   code: "export default function UserProfileCard_aB3Xy() {...}"    │
│ }                                                                   │
│ framework: "react"                                                  │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
╔═════════════════════════════════════════════════════════════════════╗
║ STAGE 1: DESIGN ITERATION (LLM Call #1)                            ║
║ Pass: design-component-iteration-from-description                  ║
╚═════════════════════════════════════════════════════════════════════╝
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ ПРОМПТЫ ИСПОЛЬЗУЕМЫЕ:                                               │
│ • System Prompt: Design Component (Iteration from Description) 2.7 │
│ • Library Components Context 2.8                                    │
│ • User Prompt: Design Iteration Instructions 2.9                   │
│                                                                     │
│ ОСОБЕННОСТИ ПРОМПТА 2.7:                                            │
│ "Your task is to modify a [Framework] component for a web app,     │
│  according to the user's request.                                   │
│  Be careful to respect the user's update request carefully."        │
│                                                                     │
│ ПРОМПТ 2.9 ВКЛЮЧАЕТ:                                                │
│ "Here is the current component data:                                │
│  - Component name: UserProfileCard_aB3Xy                           │
│  - Component description: `A user profile card with avatar...`     │
│  - New component updates query: Make the text larger and add       │
│    a delete button                                                  │
│  Design the React web component updates for the user"              │
│                                                                     │
│ LLM TASK: OpenAI Function Calling                                  │
│ Function: design_component_update_api                              │
│ Schema: Component Update Schema (5.2)                              │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ ДАННЫЕ ГЕНЕРИРУЕМЫЕ LLM:                                            │
│ {                                                                   │
│   component_update_description: "Update the profile card to have   │
│     larger text sizes (increase from text-sm to text-base) and     │
│     add a red delete button in the top right corner with a Trash   │
│     icon",                                                          │
│   component_update_icons_elements: {                               │
│     does_component_update_need_icons_elements: true,               │
│     if_so_what_component_update_icons_elements_are_needed:         │
│       ["Trash2"]  // Новая иконка для delete button               │
│   },                                                                │
│   use_library_components: [                                        │
│     {                                                               │
│       library_component_name: "Button",                            │
│       library_component_usage_reason: "For the delete action"      │
│     }                                                               │
│   ]                                                                 │
│ }                                                                   │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ ДАННЫЕ В pipeline.stages["component-design-task"]:                 │
│ {                                                                   │
│   success: true,                                                    │
│   data: {                                                           │
│     name: "UserProfileCard_aB3Xy",  // ИМЯ НЕ МЕНЯЕТСЯ!           │
│     description: {                                                  │
│       user: "Make the text larger and add a delete button",        │
│       llm: "Update the profile card to have larger text..."        │
│     },                                                              │
│     icons: ["Trash2"],  // Добавлена новая иконка                 │
│     components: [                                                   │
│       { name: "Button", usage: "For the delete action" }           │
│     ]                                                               │
│   }                                                                 │
│ }                                                                   │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
╔═════════════════════════════════════════════════════════════════════╗
║ STAGE 2: CONTEXT BUILDING (RAG - No LLM)                           ║
║ Pass: build-component-generation-context                           ║
║ ИДЕНТИЧЕН Pipeline 1                                                ║
╚═════════════════════════════════════════════════════════════════════╝
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Извлекаются примеры для:                                            │
│ • Button component (новый)                                         │
│ • Trash2 icon (новая)                                              │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
╔═════════════════════════════════════════════════════════════════════╗
║ STAGE 3: CODE GENERATION (LLM Call #2) - ОТЛИЧАЕТСЯ               ║
║ Pass: generate-component-iteration                                 ║
╚═════════════════════════════════════════════════════════════════════╝
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ ПРОМПТЫ ИСПОЛЬЗУЕМЫЕ:                                               │
│ • System Prompt: Generate Component (Iteration) 1.3                │
│ • Context Messages: pipeline.stages["component-design-context"]    │
│ • User Prompt: Generate Iteration Instructions 1.4                 │
│                                                                     │
│ КЛЮЧЕВОЕ ОТЛИЧИЕ В ПРОМПТЕ 1.4:                                     │
│ Промпт включает ТЕКУЩИЙ КОД компонента:                            │
│                                                                     │
│ "- COMPONENT NAME: UserProfileCard_aB3Xy                           │
│  - COMPONENT DESCRIPTION: A user profile card with avatar...       │
│  - CURRENT COMPONENT CODE:                                         │
│    \`\`\`tsx                                                           │
│    export default function UserProfileCard_aB3Xy() {               │
│      return (                                                       │
│        <Card className="w-full max-w-md">                          │
│          <CardHeader>...</CardHeader>                              │
│          <CardContent>                                             │
│            <h3 className="text-sm...">John Doe</h3>                │
│            ...                                                      │
│          </CardContent>                                            │
│        </Card>                                                      │
│      );                                                             │
│    }                                                                │
│    \`\`\`                                                              │
│                                                                     │
│  - DESIRED COMPONENT UPDATES:                                      │
│    Make the text larger and add a delete button                    │
│                                                                     │
│  - additional component update suggestions:                        │
│    Update the profile card to have larger text sizes...            │
│                                                                     │
│  Write the full code for the new, updated React web component"     │
│                                                                     │
│ LLM ВИДИТ:                                                          │
│ 1. Исходный код компонента                                         │
│ 2. Запрос на изменения от пользователя                             │
│ 3. Детальные предложения по изменениям от предыдущего LLM         │
│ 4. Примеры новых компонентов/иконок из RAG                         │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ ДАННЫЕ ГЕНЕРИРУЕМЫЕ LLM (streamed):                                 │
│ \`\`\`tsx                                                              │
│ "use client";                                                       │
│                                                                     │
│ import { Card, CardHeader, CardContent } from "@/components/ui...";│
│ import { Avatar, AvatarImage, AvatarFallback } from "@/components/ │
│ import { Mail, MapPin, Trash2 } from "lucide-react";  // Новое!   │
│ import { Button } from "@/components/ui/button";       // Новое!   │
│                                                                     │
│ export default function UserProfileCard_aB3Xy() {                  │
│   return (                                                          │
│     <Card className="w-full max-w-md relative">                    │
│       {/* Новая кнопка delete */}                                  │
│       <Button                                                       │
│         variant="ghost"                                             │
│         size="icon"                                                 │
│         className="absolute top-2 right-2 text-red-500"            │
│       >                                                             │
│         <Trash2 className="h-4 w-4" />                             │
│       </Button>                                                     │
│                                                                     │
│       <CardHeader>                                                  │
│         <Avatar>                                                    │
│           <AvatarImage src="/placeholder.jpg" />                   │
│           <AvatarFallback>JD</AvatarFallback>                      │
│         </Avatar>                                                   │
│       </CardHeader>                                                 │
│       <CardContent>                                                 │
│         {/* Увеличенный размер текста: text-sm → text-base */}     │
│         <h3 className="text-lg font-semibold">John Doe</h3>        │
│         <div className="flex items-center gap-2 text-base...">     │
│           <Mail className="h-4 w-4" />                             │
│           john@example.com                                          │
│         </div>                                                      │
│         <div className="flex items-center gap-2 text-base...">     │
│           <MapPin className="h-4 w-4" />                           │
│           San Francisco, CA                                         │
│         </div>                                                      │
│       </CardContent>                                                │
│     </Card>                                                         │
│   );                                                                │
│ }                                                                   │
│ \`\`\`                                                                │
│                                                                     │
│ ИЗМЕНЕНИЯ ВНЕСЕННЫЕ LLM:                                            │
│ 1. Добавлен import { Trash2 } from "lucide-react"                 │
│ 2. Добавлен import { Button } from "@/components/ui/button"       │
│ 3. Добавлен Button с Trash2 иконкой (absolute positioned)         │
│ 4. Изменены размеры текста: text-sm → text-base                   │
│ 5. Имя компонента СОХРАНЕНО: UserProfileCard_aB3Xy                │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
╔═════════════════════════════════════════════════════════════════════╗
║ STAGES 4-8: ИДЕНТИЧНЫ PIPELINES 1 & 2                              ║
╚═════════════════════════════════════════════════════════════════════╝
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Stage 4: validate-check-generated-component                        │
│ Stage 5: validate-fix-generated-component (conditional)            │
│ Stage 6: postprocess-generated-component                           │
│ Stage 7: store-component (UPDATE существующей записи в БД)         │
│ Stage 8: export-component (ПЕРЕЗАПИСЫВАЕТ файл с тем же именем)   │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ FINAL RESULT:                                                       │
│ • Компонент UserProfileCard_aB3Xy обновлен                         │
│ • Файл перезаписан: .../UserProfileCard_aB3Xy.tsx                 │
│ • БД обновлена с новым кодом и description                         │
│ • История не сохраняется (single version)                          │
└─────────────────────────────────────────────────────────────────────┘
```

### Особенности Iteration Pipeline

**1. Сохранение идентичности компонента**
- Имя компонента НЕ меняется (no new UID)
- Файл перезаписывается с тем же именем
- БД запись обновляется (INSERT OR REPLACE)
- Импорты в других компонентах остаются валидными

**2. Контекст изменений**
```
LLM видит:
├─ Текущий код полностью
├─ Исходное описание компонента
├─ Запрос на изменения от пользователя
└─ Предложения по изменениям от design LLM
```

**3. Incremental Updates**
LLM умеет делать точечные изменения:
- Добавление новых элементов (кнопки, поля)
- Изменение стилей (цвета, размеры)
- Удаление элементов
- Реорганизация layout
- Добавление новых импортов

**4. Интеллектуальное понимание контекста**
```javascript
User: "Add a delete button"
↓
LLM анализирует:
• Где должна быть кнопка? (top-right corner - логично для delete)
• Какая иконка? (Trash2 - семантически правильно)
• Какой цвет? (red - стандарт для destructive actions)
• Какой variant? (ghost - не отвлекает от основного контента)
↓
Генерирует оптимальное решение без детального описания
```

**5. No Version Control**
⚠️ **ВАЖНО**: Система не сохраняет историю версий:
- Каждая итерация перезаписывает предыдущую версию
- Нет возможности откатить изменения через OpenV0
- Рекомендуется использовать git для версионирования

### Use Cases для Iteration

**1. Визуальные доработки**
```
"Make the card wider"
"Change the text color to blue"
"Add more padding"
```

**2. Функциональные дополнения**
```
"Add a like button"
"Show timestamp"
"Add edit functionality"
```

**3. Структурные изменения**
```
"Move the avatar to the right side"
"Separate bio into a collapsible section"
"Add a footer with action buttons"
```

**4. Контентные изменения**
```
"Add more placeholder fields (phone, company)"
"Show user status badge"
"Add social media links"
```

### Сравнение всех трех пайплайнов

| Аспект | Pipeline 1 (Description) | Pipeline 2 (JSON) | Pipeline 3 (Iterate) |
|--------|--------------------------|-------------------|---------------------|
| **Вход** | Текстовое описание | JSON объект | Описание + существующий компонент |
| **Выход** | Новый компонент | Новый компонент | Обновленный компонент |
| **Имя** | Генерируется с UID | Генерируется с UID | Сохраняется |
| **LLM Задача** | Создать с нуля | Интерпретировать данные | Модифицировать существующий |
| **Контекст** | Только описание | JSON структура | Текущий код + изменения |
| **Use Case** | Новые компоненты | Display компоненты для API | Доработка существующих |

### Связь с промптами (PROMPTS_DOCUMENTATION.md)

| Stage | Prompts Used | Reference |
|-------|--------------|-----------|
| Design | System: 2.7, Context: 2.8, User: 2.9 | Group 2 - Component Design (Iteration) |
| Generation | System: 1.3, User: 1.4 | Group 1 - Component Generation (Iteration) |
| Context-Validation | Идентичны Pipelines 1 & 2 | Groups 4, 3 |

### Итеративный рабочий процесс

Типичный workflow с итерациями:

```
1. Создание начального компонента:
   POST /components/new/description
   { description: "A user profile card" }
   → UserProfileCard_aB3Xy.tsx

2. Первая итерация:
   POST /components/iterate/description
   {
     description: "Add a delete button",
     component: { name, description, code }
   }
   → UserProfileCard_aB3Xy.tsx (updated)

3. Вторая итерация:
   POST /components/iterate/description
   {
     description: "Make text larger",
     component: { name, description, code }
   }
   → UserProfileCard_aB3Xy.tsx (updated again)

4. Третья итерация:
   POST /components/iterate/description
   {
     description: "Add edit button next to delete",
     component: { name, description, code }
   }
   → UserProfileCard_aB3Xy.tsx (updated again)
```

Каждая итерация:
- Читает текущий код
- Применяет запрошенные изменения
- Сохраняет под тем же именем
- Валидирует и исправляет ошибки

---

## Общая схема всех пайплайнов

```
┌─────────────────────────────────────────────────────────────────────┐
│                     API ENDPOINTS                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  /components/new/description      /components/new/json             │
│           ↓                                ↓                        │
│    componentNew_description       componentNew_json                │
│           ↓                                ↓                        │
│           └────────────┬───────────────────┘                        │
│                        ↓                                            │
│  /components/iterate/description                                    │
│           ↓                                                         │
│    componentIterate_description                                    │
│                        ↓                                            │
└─────────────────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────────────┐
│              MULTIPASS ORCHESTRATOR (8 Stages)                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Stage 1: DESIGN                        [LLM #1] Function Calling  │
│  ├─ design-component-new-from-description                          │
│  ├─ design-component-new-from-json                                 │
│  └─ design-component-iteration-from-description                    │
│                                                                     │
│  Stage 2: CONTEXT                       [RAG] No LLM               │
│  └─ build-component-generation-context                             │
│                                                                     │
│  Stage 3: GENERATION                    [LLM #2] Code Generation   │
│  ├─ generate-component-new                                         │
│  └─ generate-component-iteration                                   │
│                                                                     │
│  Stage 4: VALIDATION CHECK              [Static Analysis]          │
│  └─ validate-check-generated-component                             │
│                                                                     │
│  Stage 5: VALIDATION FIX                [LLM #3] Conditional       │
│  └─ validate-fix-generated-component                               │
│                                                                     │
│  Stage 6: POSTPROCESSING                [Future]                   │
│  └─ postprocess-generated-component                                │
│                                                                     │
│  Stage 7: DATABASE STORAGE              [SQLite]                   │
│  └─ store-component                                                 │
│                                                                     │
│  Stage 8: FILESYSTEM EXPORT             [Write File]               │
│  └─ export-component                                                │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Сквозной поток данных

```
USER REQUEST
    ↓
┌───────────────────────┐
│ DESIGN (LLM #1)       │ → component-design-task
│ • Function calling    │   { name, description, icons, components }
│ • Structured JSON     │
└───────────────────────┘
    ↓
┌───────────────────────┐
│ CONTEXT (RAG)         │ → component-design-context
│ • Load examples       │   [{ role, content }, ...]
│ • Token limiting      │
└───────────────────────┘
    ↓
┌───────────────────────┐
│ GENERATION (LLM #2)   │ → component-code
│ • Code streaming      │   "export default function..."
│ • Constraint following│
└───────────────────────┘
    ↓
┌───────────────────────┐
│ VALIDATION            │ → component-validation-check
│ • Syntax check        │   { success: true/false, errors: [...] }
│ • Import check        │
│ • Static analysis     │
└───────────────────────┘
    ↓
    ├─ success: true ────────────────┐
    │                                 ↓
    └─ success: false                 │
        ↓                             │
    ┌───────────────────────┐         │
    │ FIX (LLM #3)          │         │
    │ • Error context       │────────→│
    │ • Code rewrite        │         │
    └───────────────────────┘         │
                                      ↓
                            ┌───────────────────────┐
                            │ POSTPROCESS           │
                            │ • Future enhancements │
                            └───────────────────────┘
                                      ↓
                            ┌───────────────────────┐
                            │ STORE (SQLite)        │
                            │ • Save metadata & code│
                            └───────────────────────┘
                                      ↓
                            ┌───────────────────────┐
                            │ EXPORT (Filesystem)   │
                            │ • Write .tsx/.svelte  │
                            └───────────────────────┘
                                      ↓
                                  SUCCESS
```

### Ключевые метрики пайплайнов

| Метрика | Значение |
|---------|----------|
| **Всего пайплайнов** | 3 (Description, JSON, Iterate) |
| **Всего stages** | 8 |
| **Всего passes** | 11 (4 design, 1 context, 2 generation, 4 validation/storage) |
| **LLM вызовов (happy path)** | 2 (Design + Generation) |
| **LLM вызовов (with errors)** | 3 (Design + Generation + Fix) |
| **Streaming stages** | 2 (Design, Generation) |
| **Validation checks** | 6 (use client, imports cleanup, syntax, missing imports, illegal imports, Svelte conversion) |

---

## Заключение

Архитектура multipass OpenV0 представляет собой хорошо структурированный пайплайн для генерации UI компонентов с использованием LLM. Ключевые преимущества:

### Преимущества

1. **Модульность**: Каждый stage решает одну задачу
2. **Композируемость**: Легко создавать новые пайплайны из существующих passes
3. **Надежность**: Множественные уровни валидации и автоматическое исправление
4. **Эффективность**: RAG для контекста, token limiting, streaming
5. **Расширяемость**: Легко добавить новые passes или модифицировать существующие

### Архитектурные паттерны

1. **Two-Phase LLM Design**
   - Phase 1 (Design): Структурированное планирование через Function Calling
   - Phase 2 (Generation): Генерация кода с примерами из RAG

2. **Accumulative Pipeline State**
   - Каждый stage добавляет данные в `pipeline.stages[]`
   - Passes читают из предыдущих stages
   - Иммутабельное состояние

3. **Error Recovery Pattern**
   - Optimistic execution (try generation first)
   - Static validation (cheap checks)
   - LLM-based fixing (expensive, only when needed)

4. **RAG-Enhanced Prompting**
   - Design phase определяет что нужно
   - Context phase достает примеры (token-limited)
   - Generation phase использует примеры

### Связь с PROMPTS_DOCUMENTATION.md

Этот документ описывает **как** промпты используются в пайплайнах, а `PROMPTS_DOCUMENTATION.md` описывает **что** содержат сами промпты. Вместе они дают полное понимание системы:

- **PROMPTS_DOCUMENTATION.md**: Текст промптов, переменные, схемы
- **AGENT_PIPELINES.md**: Последовательность, поток данных, взаимосвязи

### Возможные улучшения

1. **Версионирование компонентов**: Сохранение истории изменений
2. **Batch operations**: Генерация нескольких компонентов за раз
3. **Component composition**: Автоматическое использование существующих компонентов
4. **A/B testing**: Генерация нескольких вариантов для выбора
5. **Interactive refinement**: Пошаговое уточнение дизайна
6. **Testing generation**: Автоматическая генерация тестов для компонентов

---

**Для детального изучения промптов см.:** `PROMPTS_DOCUMENTATION.md`

**Для технических деталей multipass см.:** `MULTIPASS_ARCHITECTURE.md` (создан агентом)
