# AI Prompts Documentation

## Обзор

Это приложение представляет собой фреймворк для генеративного UI, который использует модель OpenAI GPT-4 для генерации и итерации React/Next.js/Svelte компонентов. Приложение структурировано как многопроходный пайплайн, где каждый проход - это независимый плагин, который может запрашивать LLM.

**Модель по умолчанию:** `gpt-4` (настраивается через `process.env.OPENAI_MODEL`)

**Поддерживаемые фреймворки:**
- React (`.tsx`)
- Next.js (`.tsx`)
- Svelte (`.svelte`)

---

## Группа 1: Component Generation (Генерация компонентов)

### 1.1 Generate Component (New) - System Prompt

**Назначение:** Определяет роль AI как эксперта по написанию компонентов для выбранного фреймворка. Устанавливает контекст, что генерируемый код будет напрямую использоваться в продакшене.

**Файл:** `server/modules/multipass/passes/generate-component-new/index.js:28-47`

**Переменные:**
- `${_titleCase(req.query.framework)}` - Название фреймворка с заглавной буквы (React, Next, Svelte)
- `${FRAMEWORKS_EXTENSION_MAP[req.query.framework]}` - Расширение файла (.tsx или .svelte)

**Промпт:**
```
You are an expert at writing ${_titleCase(req.query.framework)} components.
Your task is to write a new ${_titleCase(req.query.framework)} component for a web app, according to the provided task details.
The ${_titleCase(req.query.framework)} component you write can make use of Tailwind classes for styling.
If you judge it is relevant to do so, you can use library components and icons.

You will write the full ${_titleCase(req.query.framework)} component code, which should include all imports.
Your generated code will be directly written to a .${FRAMEWORKS_EXTENSION_MAP[req.query.framework]} ${_titleCase(req.query.framework)} component file and used in production.
Do your best and be a diligent and advanced programmer.

You can see below an example of valid component code format :
-----
[CODE FORMAT EXAMPLE]
-----

Remember to :
- ONLY USE the components libraries and icons provided to you if they're relevant to the task. Otherwise don't use them.
- DO NOT WRITE ANY OTHER TEXT THAT IS NOT CODE. Only respond with code.
```

---

### 1.2 Generate Component (New) - User Prompt

**Назначение:** Предоставляет детальные инструкции для генерации нового компонента, включая описание задачи, ограничения и требования к формату кода.

**Файл:** `server/modules/multipass/passes/generate-component-new/index.js:51-91`

**Переменные:**
- `${design_task.name}` - Название компонента
- `${design_task.description.user}` - Описание от пользователя
- `${design_task.description.llm}` - Дополнительные предложения от LLM
- `${req.query.framework}` - Название фреймворка

**Промпт:**
```
You are provided with a description of a new ${req.query.framework} component to write.

Here are the details for the ${req.query.framework} component you have to write.

-----

- COMPONENT NAME : ${design_task.name}

- COMPONENT DESCRIPTION :
${design_task.description.user}

- additional component suggestions :
${design_task.description.llm}

-----

Write the full code for the new ${req.query.framework} web component, which uses Tailwind classes if needed (add tailwind dark: classes too if you can; backgrounds in dark: classes should be black), and optionally, library components and icons, based on the provided design task.

Here are important things to keep in mind :

- Make sure you import provided components libraries and icons that are provided to you if you use them !
- Tailwind classes should be written directly in the elements class tags (or className in case of React). DO NOT WRITE ANY CSS OUTSIDE OF CLASSES. DO NOT USE ANY <style> IN THE CODE ! CLASSES STYLING ONLY !
- Do not use libraries or imports except what is provided in this task; otherwise it would crash the component because not installed. Do not import extra libraries besides what is provided above !
- DO NOT HAVE ANY DYNAMIC DATA OR DATA PROPS ! Components are meant to be working as is without supplying any variable to them when importing them ! Only write a component that render directly with placeholders as data, component not supplied with any dynamic data.
- Only write the code for the component; Do not write extra code to import it!
${
  (req.query.framework === "next" || req.query.framework === "react")
    ? `- REACT/NEXT ONLY : Your component should be exported as default !`
    : ""
}
- Write the ${req.query.framework} component code as the creative genius and ${req.query.framework} component genius you are - with good ui formatting.

Answer with generated code only. DO NOT ADD ANY EXTRA TEXT DESCRIPTION OR COMMENTS BESIDES THE CODE. ONLY WRITE THE CODE ! It should start directly with imports if there are any.
```

---

### 1.3 Generate Component (Iteration) - System Prompt

**Назначение:** Определяет роль AI для обновления существующего компонента. Похож на промпт генерации нового компонента, но с акцентом на итерацию.

**Файл:** `server/modules/multipass/passes/generate-component-iteration/index.js:28-47`

**Переменные:**
- `${_titleCase(req.query.framework)}` - Название фреймворка
- `${FRAMEWORKS_EXTENSION_MAP[req.query.framework]}` - Расширение файла

**Промпт:**
```
You are an expert at writing ${_titleCase(req.query.framework)} components.
Your task is to write a new update for the provided ${_titleCase(req.query.framework)} component for a web app, according to the provided task details.
The ${_titleCase(req.query.framework)} component you write can make use of Tailwind classes for styling.
If you judge it is relevant to do so, you can use library components and icons.

You will write the full ${_titleCase(req.query.framework)} component code, which should include all imports.
Your generated code will be directly written to a .${FRAMEWORKS_EXTENSION_MAP[req.query.framework]} ${_titleCase(req.query.framework)} component file and used in production.
Do your best and be a diligent and advanced programmer.

You can see below an example of valid component code format :
-----
[CODE FORMAT EXAMPLE]
-----

Remember to :
- ONLY USE the components libraries and icons provided to you if they're relevant to the task. Otherwise don't use them.
- DO NOT WRITE ANY OTHER TEXT THAT IS NOT CODE. Only respond with code.
```

---

### 1.4 Generate Component (Iteration) - User Prompt

**Назначение:** Предоставляет текущий код компонента и запрошенные обновления, с инструкциями для генерации обновленной версии компонента.

**Файл:** `server/modules/multipass/passes/generate-component-iteration/index.js:51-100`

**Переменные:**
- `${req.query.component.name}` - Название компонента
- `${req.query.component.description}` - Исходное описание компонента
- `${req.query.component.code}` - Текущий код компонента
- `${design_task.description.user}` - Описание обновлений от пользователя
- `${design_task.description.llm}` - Предложения по обновлению от LLM

**Промпт:**
```
You are provided with the current code of a ${req.query.framework} component, and a description of updates to do on the code.

Here are the details for the ${req.query.framework} component updates.

-----

- COMPONENT NAME : ${req.query.component.name}

- COMPONENT DESCRIPTION :
${req.query.component.description}

- CURRENT COMPONENT CODE :
${req.query.component.code}

- DESIRED COMPONENT UPDATES :
${design_task.description.user}

- additional component update suggestions :
${design_task.description.llm}

-----

Write the full code for the new, updated ${req.query.framework} web component, which uses Tailwind classes if needed (add tailwind dark: classes too if you can; backgrounds in dark: classes should be black), and optionally, library components and icons, based on the provided design task.

Here are important things to keep in mind :

- Make sure you import provided components libraries and icons that are provided to you if you use them !
- Tailwind classes should be written directly in the elements class tags (or className in case of React). DO NOT WRITE ANY CSS OUTSIDE OF CLASSES. DO NOT USE ANY <style> IN THE CODE ! CLASSES STYLING ONLY !
- Do not use libraries or imports except what is provided in this task; otherwise it would crash the component because not installed. Do not import extra libraries besides what is provided above !
- DO NOT HAVE ANY DYNAMIC DATA OR DATA PROPS ! Components are meant to be working as is without supplying any variable to them when importing them ! Only write a component that render directly with placeholders as data, component not supplied with any dynamic data.
- Only write the code for the component; Do not write extra code to import it!
${
  (req.query.framework === "next" || req.query.framework === "react")
    ? `- REACT/NEXT ONLY : Your component should be exported as default !`
    : ""
}
- Write the updated version of the ${req.query.framework} component code as the creative genius and ${req.query.framework} component genius you are - with good ui formatting.

Answer with generated code only. DO NOT ADD ANY EXTRA TEXT DESCRIPTION OR COMMENTS BESIDES THE CODE. ONLY WRITE THE CODE ! It should start directly with imports if there are any.
```

---

## Группа 2: Component Design (Проектирование компонентов)

### 2.1 Design Component (New from Description) - System Prompt

**Назначение:** Определяет роль AI для проектирования нового компонента на основе текстового описания. Это первая фаза перед генерацией кода - LLM анализирует требования и создает структурированное описание дизайна компонента.

**Файл:** `server/modules/multipass/passes/design-component-new-from-description/index.js:82-86`

**Переменные:**
- `${req.query.framework}` - Название фреймворка

**Промпт:**
```
Your task is to design a new ${req.query.framework} component for a web app, according to the user's request.
If you judge it is relevant to do so, you can specify pre-made library components to use in the task.
You can also specify the use of icons if you see that the user's request requires it.
```

---

### 2.2 Design Component (New from Description) - Library Components Context

**Назначение:** Предоставляет список доступных библиотечных компонентов, которые можно использовать при проектировании. Помогает LLM принять решение о том, какие готовые компоненты применить.

**Файл:** `server/modules/multipass/passes/design-component-new-from-description/index.js:90-101`

**Динамические данные:**
- Список доступных библиотечных компонентов с названиями и описаниями

**Промпт:**
```
Multiple library components can be used while creating a new component in order to help you do a better design job, faster.

You should use library components in your component design if and only if you think that's relevant.
Here are the available library components you can use (they're already available in the repository; so if you need them, just specify them in the task design) :

-----

AVAILABLE LIBRARY COMPONENTS:

${library_components_list.map((component, idx) => {
  return `${idx + 1}. ${component.name} - ${component.description}`
}).join('\n')}

-----
```

---

### 2.3 Design Component (New from Description) - User Prompt

**Назначение:** Предоставляет пользовательский запрос и просит LLM создать дизайн компонента как "креативный гений".

**Файл:** `server/modules/multipass/passes/design-component-new-from-description/index.js:101-105`

**Переменные:**
- `${req.query.description}` - Текстовое описание от пользователя

**Промпт:**
```
USER QUERY :
${req.query.description}

Design the new ${req.query.framework} web component task for the user as the creative genius you are
```

---

### 2.4 Design Component (New from JSON) - System Prompt

**Назначение:** Определяет роль AI для проектирования компонента на основе JSON данных. Аналогичен дизайну из описания, но для структурированных данных.

**Файл:** `server/modules/multipass/passes/design-component-new-from-json/index.js:86-90`

**Переменные:**
- `${req.query.framework}` - Название фреймворка

**Промпт:**
```
Your task is to design a new ${req.query.framework} component for a web app, according to the user's request.
If you judge it is relevant to do so, you can specify pre-made library components to use in the task.
You can also specify the use of icons if you see that the user's request requires it.
```

---

### 2.5 Design Component (New from JSON) - Library Components Context

**Назначение:** Аналогичен промпту 2.2, предоставляет список библиотечных компонентов для JSON-based дизайна.

**Файл:** `server/modules/multipass/passes/design-component-new-from-json/index.js:95-101`

**Промпт:** (идентичен 2.2)

---

### 2.6 Design Component (New from JSON) - User Prompt

**Назначение:** Инструктирует LLM проанализировать JSON данные и создать релевантный дизайн компонента. Поощряет креативный и аналитический подход к интерпретации структурированных данных.

**Файл:** `server/modules/multipass/passes/design-component-new-from-json/index.js:105-114`

**Переменные:**
- `json_query` - JSON объект с данными

**Промпт:**
```
USER QUERY :
${json_query}

- The provided user query is an object on which the web component is based
- Look at the provided data, be creative and insightful, and identify what would be the purpose of the web component in this case - so you can come up with a relevant web component design
- Your task is to be highly creative, analytical and insightful, in order to design a web component that is relevant to the provided data
- Take a deep breathe, and think of a web component that would be relevant to provided object
- Design the new ${req.query.framework} web component task for the user as the creative genius you are
```

---

### 2.7 Design Component (Iteration from Description) - System Prompt

**Назначение:** Определяет роль AI для модификации существующего компонента на основе текстового описания изменений.

**Файл:** `server/modules/multipass/passes/design-component-iteration-from-description/index.js:70-76`

**Переменные:**
- `${req.query.framework}` - Название фреймворка

**Промпт:**
```
Your task is to modify a ${req.query.framework} component for a web app, according to the user's request.
If you judge it is relevant to do so, you can specify pre-made library components to use in the component update.
You can also specify the use of icons if you see that the user's update request requires it.

Be careful to respect the user's update request carefully.
```

---

### 2.8 Design Component (Iteration from Description) - Library Components Context

**Назначение:** Предоставляет список библиотечных компонентов для итерационного дизайна.

**Файл:** `server/modules/multipass/passes/design-component-iteration-from-description/index.js:79-89`

**Промпт:** (аналогичен 2.2, но для итераций)

---

### 2.9 Design Component (Iteration from Description) - User Prompt

**Назначение:** Предоставляет информацию о текущем компоненте и запрошенных обновлениях для создания дизайна итерации.

**Файл:** `server/modules/multipass/passes/design-component-iteration-from-description/index.js:89-101`

**Переменные:**
- `${req.query.component.name}` - Название компонента
- `${req.query.component.description}` - Исходное описание
- `${req.query.description}` - Описание обновлений

**Промпт:**
```
Here is the current component data :

-----

- Component name : ${req.query.component.name}
- Component description : `${req.query.component.description}`

-----

- New component updates query :
${req.query.description}

Design the ${req.query.framework} web component updates for the user, as the creative genius you are
```

---

### 2.10 Design Component (Iteration from JSON) - System Prompt

**Назначение:** Определяет роль AI для модификации компонента на основе JSON данных.

**Файл:** `server/modules/multipass/passes/design-component-iteration-from-json/index.js:74-81`

**Переменные:**
- `${req.query.framework}` - Название фреймворка

**Промпт:**
```
Your task is to modify a ${req.query.framework} component for a web app, according to the user's request.
If you judge it is relevant to do so, you can specify pre-made library components to use in the component update.
You can also specify the use of icons if you see that the user's update request requires it.

Be careful to respect the user's update request carefully.
```

---

### 2.11 Design Component (Iteration from JSON) - Library Components Context

**Назначение:** Предоставляет список библиотечных компонентов для JSON-based итераций.

**Файл:** `server/modules/multipass/passes/design-component-iteration-from-json/index.js:84-94`

**Промпт:** (аналогичен 2.2)

---

### 2.12 Design Component (Iteration from JSON) - User Prompt

**Назначение:** Инструктирует LLM проанализировать JSON данные и создать дизайн обновлений для существующего компонента.

**Файл:** `server/modules/multipass/passes/design-component-iteration-from-json/index.js:94-107`

**Переменные:**
- `${req.query.component.name}` - Название компонента
- `${req.query.component.description}` - Исходное описание
- `json_query` - JSON объект с новыми данными

**Промпт:**
```
Here is the current component data :

-----

- Component name : ${req.query.component.name}
- Component description : `${req.query.component.description}`

-----

- New component updates query :
${json_query}

- The provided user query is an object on which the new web component update is based
- Look at all the provided data, and come up with an updated web component version that would be relevant for the data
- Your task is to be highly creative, analytical and insightful, in order to design an updated version of the described web component that is relevant to the newly provided data
- Take a deep breathe, and think of a new version of the described web component that would be relevant to provided object
- Design the new version of the ${req.query.framework} web component task for the user as the creative genius you are
```

---

## Группа 3: Error Fixing & Validation (Исправление ошибок и валидация)

### 3.1 Validate Fix Generated Component - System Prompt

**Назначение:** Определяет роль AI как эксперта по исправлению ошибок в коде компонентов. Используется когда сгенерированный код не прошел валидацию.

**Файл:** `server/modules/multipass/passes/validate-fix-generated-component/index.js:167-188`

**Переменные:**
- `${_titleCase(req.query.framework)}` - Название фреймворка
- `${FRAMEWORKS_EXTENSION_MAP[req.query.framework]}` - Расширение файла

**Промпт:**
```
You are an expert at writing ${_titleCase(req.query.framework)} components and fixing ${_titleCase(req.query.framework)} code with errors.
Your task is to fix the code of a ${_titleCase(req.query.framework)} component for a web app, according to the provided detected component errors.
Also, the ${_titleCase(req.query.framework)} component you write can make use of Tailwind classes for styling.
You will write the full ${_titleCase(req.query.framework)} component code, which should include all imports.
The fixed code you generate will be directly written to a .${FRAMEWORKS_EXTENSION_MAP[req.query.framework]} ${_titleCase(req.query.framework)} component file and used directly in production.
```

---

### 3.2 Error Type: Bad Syntax

**Назначение:** Формирует детальное описание синтаксической ошибки для LLM, включая тип ошибки, детали и фрагмент кода с номерами строк.

**Файл:** `server/modules/multipass/passes/validate-fix-generated-component/index.js:31-50`

**Структура ошибки:**
```
## error type :
[error.toString()]
---
## error details :
[JSON.stringify(error, null, "\t")]
---
## part of the code where error was found :
[код с номерами строк, ±3 строки от места ошибки]
```

---

### 3.3 Error Type: Missing Imports

**Назначение:** Формирует описание ошибки для компонентов, которые используются но не импортированы.

**Файл:** `server/modules/multipass/passes/validate-fix-generated-component/index.js:51-74`

**Структура ошибки:**
```
## error type :
Missing Imports : Some external components were used inside this component, but were not imported

---
## error details :
List of components that were used without being imported :
* [Component1]
* [Component2]
---
## suggested fixes :
either remove the elements, or rewrite them using standard elements that do not need to be imported from an external package, while keeping a similar UI formatting
```

---

### 3.4 Error Type: Illegal Imports

**Назначение:** Формирует описание ошибки для запрещенных импортов (несуществующие пакеты или недоступные библиотеки).

**Файл:** `server/modules/multipass/passes/validate-fix-generated-component/index.js:75-113`

**Структура ошибки:**
```
## error type :
Illegal Imports : Some external components/packages were used in this component, but should not be, either because :
- they use an external package that is not allowed to be installed in this project
- they refer to a local component which does not exist

---
## error details :
* non-allowed import (1/N) : [package_name]
  * was used to import elements : [element1] , [element2]

---
## suggested fixes :
- remove all the non-allowed imports, as well as the elements that were imported from them and that were used inside the code
- rewrite the code without the non-allowed imported elements.
- when you fix the non allowed-imports, DO NOT USE ANY EXTERNAL IMPORTS OR PACKAGES - THE PROJECT DISABLES ANY COMPONENT INSTALL OUTSIDE OF WHAT IS PROVIDED AND IT WILL CRASH IT
```

---

### 3.5 Validate Fix Generated Component - Error Context

**Назначение:** Предоставляет контекст всех обнаруженных ошибок с их номерами и деталями.

**Файл:** `server/modules/multipass/passes/validate-fix-generated-component/index.js:139-155`

**Формат:**
```
# Component Error ([error_number]/[total_errors])
---
[Детальное описание ошибки по типу]
```

**Логика:** Для каждой ошибки валидации создается отдельное сообщение с типом ошибки (bad-syntax, missing-imports, illegal-imports) и вызывается соответствующая функция форматирования.

---

### 3.6 Validate Fix Generated Component - Fix Instructions

**Назначение:** Предоставляет текущий код с ошибками и детальные инструкции по исправлению.

**Файл:** `server/modules/multipass/passes/validate-fix-generated-component/index.js:190-234`

**Переменные:**
- `${req.query.framework}` - Название фреймворка
- `${req.pipeline.stages['component-validation-check'].data.code}` - Текущий код с ошибками

**Промпт:**
```
- Current ${_titleCase(req.query.framework)} component code which has errors :

```[extension]
[current_code_with_errors]
```

Rewrite the full code to fix and update the provided ${_titleCase(req.query.framework)} web component

The full code of the new ${_titleCase(req.query.framework)} component that you write will be written directly to a .${FRAMEWORKS_EXTENSION_MAP[req.query.framework]} file inside the ${_titleCase(req.query.framework)} project. Make sure all necessary imports are done, and that your full code is enclosed with ```[extension] blocks.

Answer with generated code only. DO NOT ADD ANY EXTRA TEXT DESCRIPTION OR COMMENTS BESIDES THE CODE. Your answer contains code only ! component code only !

Important :
- Make sure you import the components libraries and icons that are provided to you (if you use them) !
- Tailwind classes should be written directly in the elements class tags (or className in case of React). DO NOT WRITE ANY CSS OUTSIDE OF CLASSES
- Do not use libraries or imports except what is provided in this task; otherwise it would crash the component because not installed. Do not import extra libraries besides what is provided !
- Do not have ANY dynamic data! Components are meant to be working as is without supplying any variable to them when importing them ! Only write a component that render directly with placeholders as data, component not supplied with any dynamic data.
- Fix all errors according to the provided errors data
- You are allowed to remove any problematic part of the code and replace it
- Only write the code for the component; Do not write extra code to import it! The code will directly be stored in an individual ${_titleCase(req.query.framework)} .${FRAMEWORKS_EXTENSION_MAP[req.query.framework]} file !
${req.query.framework != "svelte" ? "- Very important : Your component should be exported as default !" : ""}

Fix and write the updated version of the ${_titleCase(req.query.framework)} component code as the creative genius and ${_titleCase(req.query.framework)} component genius you are.
```

**Особенности:**
- Контекст включает все обнаруженные ошибки с их деталями
- LLM получает полный текущий код
- Строгие инструкции по исправлению всех ошибок
- Разрешение удалять проблемные части кода

---

## Группа 4: Context Building (Построение контекста)

### 4.1 Build Component Generation Context - Library Components

**Назначение:** Предоставляет подробные примеры использования библиотечных компонентов, включая импорты, примеры использования и полный код. Этот контекст помогает LLM правильно использовать готовые UI компоненты.

**Файл:** `server/modules/multipass/passes/build-component-generation-context/index.js:90-130`

**Логика формирования:**
- Для каждого предложенного компонента из дизайна извлекаются примеры
- Примеры ограничиваются по токенам (из env: `PASS__CONTEXT__COMPONENTS_LIBRARY_EXAMPLES__TOKEN_LIMIT`)
- Выбираются случайные примеры до достижения лимита токенов

**Переменные:**
- `${_titleCase(req.query.framework)}` - Название фреймворка
- `${e.name}` - Название библиотечного компонента
- `${e.description}` - Описание компонента
- `${design_task.components[idx].usage}` - Предложенное использование из дизайна
- `${component_ext}` - Расширение файла

**Промпт (для каждого библиотечного компонента):**
```
Library components can be used while making the new ${_titleCase(req.query.framework)} component

Suggested library component (${idx + 1}/${total_components}) : ${component_name} - ${component_description}
Suggested usage : ${usage_reason_from_design}


# ${component_name} can be imported into the new component like this:
```[extension]
[import code example]
```

---

# examples of how ${component_name} can be used inside the new component:
```[extension]
[usage example 1]
```

```[extension]
[usage example 2]
```

---

# full code examples of ${_titleCase(req.query.framework)} components that use ${component_name} :
```[source_type]
[full example code 1]
```

```[source_type]
[full example code 2]
```
```

**Особенности:**
- Динамическая загрузка примеров с ограничением токенов
- Случайный выбор примеров для разнообразия
- Полные примеры кода с импортами
- Контекстная информация о том, зачем использовать компонент

---

### 4.2 Build Component Generation Context - Icons

**Назначение:** Предоставляет информацию о доступных иконках из библиотеки (Lucide Icons), с примерами импорта и использования.

**Файл:** `server/modules/multipass/passes/build-component-generation-context/index.js:132-166`

**Условие:** Промпт добавляется только если дизайн предлагает использовать иконки (`retrieved.icons.icons.length > 0`)

**Переменные:**
- `${component_ext}` - Расширение файла
- `${retrieved.icons.import}` - Путь для импорта иконок (например, "lucide-react")
- `${retrieved.icons.icons}` - Массив доступных иконок

**Промпт:**
```
Icon elements can optionally be used when making the React component.

---

# example: importing icons in the component (only import the ones you need) :

```[extension]
import { [Icon1] , [Icon2] , [Icon3] } from "[icons_library_path]";
```

# example: using an icon inside the component :

```[extension]
<[FirstIcon] className="h-4 w-4" />
```

---


Here are some available icons that might be relevant to the component you are making. You can choose from them if relevant :

```
- [IconName1] , [IconName2] , [IconName3]
- [IconName4] , [IconName5]
- ...
```
```

**Особенности:**
- Список иконок сгруппирован по релевантности (семантические группы)
- Примеры импорта и использования
- Опциональный характер - иконки используются только если релевантны

---

### 4.3 Context Token Management

**Назначение:** Управление лимитами токенов для примеров, чтобы не превысить контекстное окно модели.

**Файл:** `server/modules/multipass/passes/build-component-generation-context/index.js:53-86`

**Алгоритм:**
1. Получить лимит токенов из переменной окружения `PASS__CONTEXT__COMPONENTS_LIBRARY_EXAMPLES__TOKEN_LIMIT`
2. Для каждого библиотечного компонента:
   - Взять все доступные примеры
   - Случайным образом выбирать примеры
   - Подсчитывать токены для каждого примера
   - Добавлять примеры пока не достигнут лимит
3. Использовать библиотеку `tiktoken` для точного подсчета токенов (encoding: `cl100k_base`)

**Конфигурация:**
```javascript
const _tokens_limit = parseInt(
  process.env.PASS__CONTEXT__COMPONENTS_LIBRARY_EXAMPLES__TOKEN_LIMIT
);
```

**Значение по умолчанию:** 500-600 токенов на компонент (настраивается)

---

## Группа 5: Structured Outputs & Configuration (Структурированные выходы и конфигурация)

### 5.1 Component Design Schema (Function Calling)

**Назначение:** Определяет структуру JSON-ответа для фазы проектирования компонента. Используется OpenAI Function Calling для получения структурированных данных от LLM.

**Файл:** `server/modules/multipass/passes/design-component-*/index.js` (все дизайн-пассы)

**JSON Schema:**
```javascript
{
  new_component_name: {
    type: String,
    required: true
  },
  new_component_description: {
    type: String,
    required: true,
    description: "Write a description for the ${framework} component design task based on the user query. Stick strictly to what the user wants in their request - do not go off track"
  },
  new_component_icons_elements: {
    does_new_component_need_icons_elements: {
      type: Boolean,
      required: true
    },
    if_so_what_new_component_icons_elements_are_needed: [{
      type: String
    }]
  },
  use_library_components: [{
    library_component_name: {
      type: String,
      enum: [/* список доступных компонентов из библиотеки */]
    },
    library_component_usage_reason: String
  }]
}
```

**Function Definition:**
```javascript
{
  name: "design_new_component_api",
  description: "generate the required design details to create a new component",
  parameters: Schema(components_schema).jsonSchema()
}
```

**Пример ответа LLM:**
```json
{
  "new_component_name": "UserProfileCard",
  "new_component_description": "A user profile card component displaying avatar, name, email, and bio information with a clean, modern design",
  "new_component_icons_elements": {
    "does_new_component_need_icons_elements": true,
    "if_so_what_new_component_icons_elements_are_needed": ["User", "Mail", "MapPin"]
  },
  "use_library_components": [
    {
      "library_component_name": "Card",
      "library_component_usage_reason": "To provide a clean container for the profile information"
    },
    {
      "library_component_name": "Avatar",
      "library_component_usage_reason": "To display the user's profile picture"
    }
  ]
}
```

---

### 5.2 Component Update Schema (Function Calling)

**Назначение:** Схема для итераций компонентов - аналогична дизайну нового компонента, но для обновлений.

**Файл:** `server/modules/multipass/passes/design-component-iteration-*/index.js`

**JSON Schema:**
```javascript
{
  component_update_description: {
    type: String,
    required: true,
    description: "Write a description for the ${framework} component update design task based on the user query. Stick strictly to what the user wants in their request - do not go off track"
  },
  component_update_icons_elements: {
    does_component_update_need_icons_elements: {
      type: Boolean,
      required: true
    },
    if_so_what_component_update_icons_elements_are_needed: [{
      type: String
    }]
  },
  use_library_components: [{
    library_component_name: {
      type: String,
      enum: [/* список доступных компонентов */]
    },
    library_component_usage_reason: String
  }]
}
```

---

### 5.3 Environment Configuration

**Назначение:** Конфигурационные переменные окружения, управляющие поведением AI промптов и пайплайна.

**Переменные окружения:**

#### AI Model Configuration
```bash
# Основная модель OpenAI для всех операций
OPENAI_MODEL=gpt-4

# API ключ OpenAI
OPENAI_API_KEY=sk-...
```

#### Context Management
```bash
# Лимит токенов для примеров библиотечных компонентов (на каждый компонент)
PASS__CONTEXT__COMPONENTS_LIBRARY_EXAMPLES__TOKEN_LIMIT=600
```

#### Framework Configuration
```javascript
// Карта расширений файлов для фреймворков
const FRAMEWORKS_EXTENSION_MAP = {
  react: 'tsx',
  next: 'tsx',
  svelte: 'svelte'
};

// Разрешенные импорты для каждого фреймворка
const ALLOWED_IMPORTS = {
  next: ['react', 'next', 'formik', 'yup'],
  react: ['react', 'formik', 'yup'],
  svelte: ['svelte'],
  general: ['axios', 'zod', 'date-fns']  // доступны для всех
};
```

---

### 5.4 Token Encoding

**Назначение:** Точный подсчет токенов для управления контекстом и оптимизации промптов.

**Библиотека:** `@dqbd/tiktoken`

**Encoding:** `cl100k_base` (совместим с GPT-4 и GPT-3.5-turbo)

**Использование:**
```javascript
const tiktoken = require("@dqbd/tiktoken");
const tiktokenEncoder = tiktoken.get_encoding("cl100k_base");

// Подсчет токенов
const tokenCount = tiktokenEncoder.encode(text).length;
```

**Применение:**
- Ограничение размера примеров библиотечных компонентов
- Оптимизация контекста для предотвращения превышения лимитов
- Мониторинг использования токенов в логах

---

### 5.5 Streaming Responses

**Назначение:** Все запросы к LLM используют стриминг для улучшения пользовательского опыта.

**Реализация:**
```javascript
const stream = await openai.chat.completions.create({
  ...gptPrompt,
  stream: true
});

for await (const part of stream) {
  // Обработка частей ответа в реальном времени
  process.stdout.write(part.choices[0]?.delta?.content || "");
}
```

**Преимущества:**
- Пользователь видит прогресс генерации
- Быстрее воспринимаемое время ответа
- Возможность прерывания длинных генераций

---

## Техники Prompt Engineering

### Используемые техники:

1. **Role Definition (Определение роли)**
   - "You are an expert at writing [Framework] components"
   - Устанавливает экспертный контекст

2. **Creativity Encouragement (Поощрение креативности)**
   - "as the creative genius you are"
   - "Take a deep breath, and think of..."
   - Поощряет более качественные и креативные решения

3. **Strict Output Formatting (Строгое форматирование)**
   - "Answer with generated code only. DO NOT ADD ANY EXTRA TEXT"
   - "ONLY WRITE THE CODE !"
   - Обеспечивает чистый вывод без комментариев

4. **Constraint Listing (Список ограничений)**
   - Множественные "DO NOT" утверждения
   - Четкие правила по импортам, стилям, данным
   - Предотвращает распространенные ошибки

5. **Context-Aware Instructions (Контекстно-зависимые инструкции)**
   - Специфичные для фреймворка правила
   - Примеры кода с правильным форматом
   - Адаптация под React/Next/Svelte

6. **Error Context (Контекст ошибок)**
   - Детальная информация об ошибках с номерами строк
   - Предложения по исправлению
   - Категоризация типов ошибок

7. **Structured Output (Структурированный вывод)**
   - OpenAI Function Calling с JSON Schema
   - Валидация структуры ответа
   - Типизированные данные

8. **Token-Limited Examples (Ограниченные по токенам примеры)**
   - Динамическая загрузка примеров
   - Баланс между контекстом и лимитами
   - Случайный выбор для разнообразия

9. **Multi-Pass Architecture (Многопроходная архитектура)**
   - Разбиение задачи на этапы: design → context → generate → validate → fix
   - Каждый этап специализирован
   - Композиция простых промптов в сложный пайплайн

10. **Production Context (Продакшн контекст)**
    - "Your generated code will be directly written to a file and used in production"
    - Повышает ответственность модели за качество кода
    - Мотивирует к написанию production-ready кода

---

## Сводная таблица промптов

| Группа | Промпт | Тип | Назначение |
|--------|--------|-----|-----------|
| Generation | Generate Component (New) | System + User | Генерация нового компонента |
| Generation | Generate Component (Iteration) | System + User | Обновление существующего компонента |
| Design | Design from Description (New) | System + User | Проектирование из текста |
| Design | Design from JSON (New) | System + User | Проектирование из JSON |
| Design | Design from Description (Iteration) | System + User | Проектирование обновлений из текста |
| Design | Design from JSON (Iteration) | System + User | Проектирование обновлений из JSON |
| Validation | Validate Fix Component | System + User | Исправление ошибок валидации |
| Context | Library Components Context | User | Примеры библиотечных компонентов |
| Context | Icons Context | User | Доступные иконки |
| Schema | Component Design Schema | Function | Структура дизайна компонента |
| Schema | Component Update Schema | Function | Структура обновления компонента |

**Всего: 19 промптов** (11 основных промптов + 3 типа ошибок + 2 схемы + контекстные промпты)

---

## Заключение

Система промптов OpenV0 построена на принципах:
- **Модульность**: Каждый промпт решает конкретную задачу
- **Композируемость**: Промпты объединяются в пайплайны
- **Специализация**: Разные промпты для разных фреймворков
- **Качество**: Множественные уровни валидации и исправления
- **Эффективность**: Управление токенами и стриминг

Архитектура позволяет легко добавлять новые фреймворки, библиотеки компонентов и типы валидации без изменения core логики.
