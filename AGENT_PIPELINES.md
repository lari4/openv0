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
