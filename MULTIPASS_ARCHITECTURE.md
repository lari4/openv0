# OpenV0 Multipass Architecture Analysis

## Overview
The multipass system is a sequential plugin execution framework that orchestrates component generation through multiple specialized passes (stages). Each pass transforms data from previous stages, building upon them to generate, validate, and export UI components.

**Core Location**: `/home/user/openv0/server/modules/multipass/`

---

## 1. MULTIPASS ORCHESTRATOR & ENTRY POINTS

### Main Orchestrator (`/server/modules/multipass/index.js`)
The orchestrator provides two main interfaces:

#### `multipass.preset(req)` - Preset-Based Pipeline
- **Input**: `{ stream, preset, query }`
- **Function**: Looks up preset in `PRESETS_MAP` and runs `multipass.run()` with predefined passes
- **Stream**: Used for real-time updates to frontend via `PassThrough` stream

#### `multipass.run(req)` - Custom Pipeline
- **Input**: `{ stream, query, passes, preset? }`
- **Function**: Executes passes sequentially, building cumulative pipeline state
- **Pipeline State Structure**:
  ```javascript
  execution_multipass = {
    passes: {
      [passName]: { index, response }
    },
    stages: {
      [responseType]: { success, data }
    }
  }
  ```

### API Entry Points (`/server/api.js`)

**Endpoint 1: POST `/components/new/description`**
- Triggers: `componentNew_description` preset
- Query params: `{ description, framework, components, icons }`
- Purpose: Generate new component from text description

**Endpoint 2: POST `/components/new/json`**
- Triggers: `componentNew_json` preset
- Query params: `{ json, framework, components, icons }`
- Purpose: Generate new component from JSON object (API responses, data models)

**Endpoint 3: POST `/components/iterate/description`**
- Triggers: `componentIterate_description` preset
- Query params: `{ description, component, framework, components, icons }`
- Purpose: Iterate on existing component with text update description
- Note: Requires existing `component` with `{ name, description, code }`

---

## 2. PRESETS & PIPELINE PATHS

All presets defined in `/server/modules/multipass/presets/index.js`

### PRESET 1: `componentNew_description`
**Description**: Generate a new component from a text description

**Pass Sequence**:
1. `design-component-new-from-description`
2. `build-component-generation-context`
3. `generate-component-new`
4. `validate-check-generated-component`
5. `validate-fix-generated-component`
6. `postprocess-generated-component`
7. `store-component`
8. `export-component`

---

### PRESET 2: `componentNew_json`
**Description**: Generate a new component from a JSON object

**Pass Sequence**:
1. `design-component-new-from-json`
2. `build-component-generation-context`
3. `generate-component-new`
4. `validate-check-generated-component`
5. `validate-fix-generated-component`
6. `postprocess-generated-component`
7. `store-component`
8. `export-component`

---

### PRESET 3: `componentIterate_description`
**Description**: Iterate on a previously generated component from update description

**Pass Sequence**:
1. `design-component-iteration-from-description`
2. `build-component-generation-context`
3. `generate-component-iteration`
4. `validate-check-generated-component`
5. `validate-fix-generated-component`
6. `postprocess-generated-component`
7. `store-component`
8. `export-component`

---

## 3. DETAILED PASS ANALYSIS

### DESIGN PASSES (Initial Planning)

#### Pass 1a: `design-component-new-from-description`
- **Input**: `req.query.description` (user text)
- **Output Type**: `component-design-task`
- **LLM Task**: Uses OpenAI function calling to:
  - Name the component
  - Write design description
  - Identify required icons
  - Select library components to use
- **Streaming**: Streams function call arguments to frontend
- **Data Shape**:
  ```javascript
  {
    name: "ComponentName_XXXXX",           // + random 5-char UID
    description: { user, llm },
    icons: false | ["icon1", "icon2"],
    components: false | [{ name, usage }]
  }
  ```

#### Pass 1b: `design-component-new-from-json`
- **Input**: `req.query.json` (JSON string or object)
- **Output Type**: `component-design-task` (same structure)
- **LLM Task**: Analyzes JSON structure to design relevant component
- **Difference from 1a**: Takes JSON as input instead of description

#### Pass 1c: `design-component-iteration-from-description`
- **Input**: `req.query.description` (update request) + `req.query.component` (existing component)
- **Output Type**: `component-design-task`
- **LLM Task**: Determines what changes to make to existing component
- **Key Difference**: `component.name` is preserved (no new UID)

#### Pass 1d: `design-component-iteration-from-json`
- **Input**: `req.query.description` (JSON update) + `req.query.component` (existing)
- **Output Type**: `component-design-task`
- **Similar to 1c**: Iteration variant for JSON input

---

### CONTEXT BUILDING PASS

#### Pass 2: `build-component-generation-context`
- **Dependency**: Reads from `pipeline.stages["component-design-task"]`
- **Output Type**: `component-design-context`
- **Purpose**: Retrieves library components and icons documentation
- **RAG System**: Uses two RAG modules:
  - `rag_components.js`: Retrieves component documentation, examples, import statements
  - `rag_icons.js`: Retrieves icon definitions and import statements
- **Token Management**: Limits example tokens per component using tiktoken
- **Data Shape**:
  ```javascript
  [
    { role: "user", content: "Library component info..." },
    { role: "user", content: "Icons available..." }
  ]
  ```
- **Feeds Into**: Generation passes as part of system context

---

### GENERATION PASSES (LLM Code Generation)

#### Pass 3a: `generate-component-new`
- **Dependencies**: 
  - `pipeline.stages["component-design-task"]` (component plan)
  - `pipeline.stages["component-design-context"]` (library docs + examples)
- **Output Type**: `component-code`
- **LLM Task**: Writes full component code based on design task
- **Code Extraction**: Parses response for code blocks (```tsx/svelte blocks)
- **Constraints Enforced**:
  - Tailwind-only styling (no external CSS)
  - No dynamic data/props (static placeholders only)
  - Only approved library imports
  - Default export required (React/Next)
  - Proper "use client" declarations
- **Streaming**: Streams generated code to frontend

#### Pass 3b: `generate-component-iteration`
- **Dependencies**: Same as 3a
- **Output Type**: `component-code`
- **Difference**: Also includes current component code in prompt for context
- **Uses**: Existing `req.query.component.code` for reference

---

### VALIDATION PASSES

#### Pass 4: `validate-check-generated-component`
- **Dependency**: `pipeline.stages["component-code"]`
- **Output Type**: `component-validation-check`
- **Validation Steps** (sequential):
  1. **Pre-processing**: Svelte specific handling
  2. **Import Cleanup**: Uses `import-fixer` to remove unused imports
  3. **"use client" Check**: Adds if missing (React/Next only)
  4. **Svelte Conversion**: If Svelte, converts from pseudo-React back to Svelte
  5. **Babel AST Parse**: For React/Next frameworks
  6. **Missing Imports**: Checks all JSX elements are imported
  7. **Illegal Imports**: Checks imports against whitelist:
     - General: `axios`, `zod`, `date-fns`
     - Framework-specific: `react`, `next`, `formik`, `yup`
     - Components: From library metadata
     - Icons: From icons library metadata
- **Errors Captured**:
  - `bad-syntax`: Babel parse errors
  - `missing-imports`: Used elements not imported
  - `illegal-imports`: Disallowed packages
- **Data Return**:
  ```javascript
  {
    validation_errors: [{error, data}],
    code: validatedCode  // cleaned + imports fixed
  }
  ```

#### Pass 5: `validate-fix-generated-component`
- **Dependency**: `pipeline.stages["component-validation-check"]`
- **Output Type**: `component-validation-fix`
- **Logic**:
  - IF validation passed: Pass through code from validation check
  - IF validation failed: 
    - Format errors for LLM consumption
    - Call LLM to fix code
    - Re-run `validate-check-generated-component.validate()` on fixed code
    - Return result of re-validation
- **Error Formatting Functions**:
  - `error_badSyntax()`: Shows parse errors with line context
  - `error_missingImports()`: Lists missing imports
  - `error_illegalImports()`: Lists disallowed packages
- **Retry Logic**: Implicit - if LLM fixes still don't validate, returns `success: false`

---

### POST-PROCESSING PASS

#### Pass 6: `postprocess-generated-component`
- **Dependency**: `pipeline.stages["component-validation-fix"]`
- **Output Type**: `component`
- **Current Implementation**: Simple pass-through
- **Future Purpose**: Additional code transformations, optimizations
- **Data Shape**:
  ```javascript
  {
    version: timestamp,
    code: finalCode
  }
  ```

---

### STORAGE & EXPORT PASSES

#### Pass 7: `store-component`
- **Dependencies**: 
  - `pipeline.stages["component"]` (final code)
  - `pipeline.stages["component-design-task"]` (metadata)
- **Output Type**: `component-stored`
- **Database**: SQLite via Sequelize
- **Tables**:
  - `Component` table (successful generations):
    - `name`, `version`, `description`, `framework`, `components`, `icons`, `code`, `query`, `logs`
  - `Fail` table (failed generations):
    - `timestamp`, `query`, `logs`
- **Conditional Storage**:
  - If `component.success == true`: Store to `Component` table
  - If `component.success == false`: Store to `Fail` table
- **Data Return**: Database ID of stored record

#### Pass 8: `export-component`
- **Dependency**: `pipeline.stages["component"]`
- **Output Type**: `component-export`
- **Framework-Specific Export** (dynamic require):
  - `export_react.js`: Exports to `{WEBAPP_ROOT}/src/components/openv0_generated/`
  - `export_svelte.js`: Exports to `{WEBAPP_ROOT}/src/lib/openv0_generated/`
  - `export_next.js`: Exports to `{WEBAPP_ROOT}/src/components/openv0_generated/` (same as React)
- **Filename**: `{ComponentName}_{version}.{tsx|svelte}`
- **Directory Structure**: `openv0_generated/{ComponentName}/`
- **File Writing**: Synchronous file write to webapp directory
- **Data Return**: Path to exported file

---

## 4. DATA FLOW & PIPELINE STATE

### Pipeline State Structure
```javascript
execution_multipass = {
  passes: {
    "design-component-new-from-description": {
      index: 0,
      response: { type, success, data }
    },
    "build-component-generation-context": {
      index: 1,
      response: { type, success, data }
    },
    // ... more passes
  },
  stages: {
    "component-design-task": {
      success: true,
      data: { name, description, icons, components }
    },
    "component-design-context": {
      success: true,
      data: [ { role, content }, ... ]
    },
    "component-code": {
      success: true,
      data: codeString
    },
    "component-validation-check": {
      success: true|false,
      data: { validation_errors, code }
    },
    "component-validation-fix": {
      success: true|false,
      data: { validation_errors, code }
    },
    "component": {
      success: true|false,
      data: { version, code }
    },
    "component-stored": {
      success: true|false,
      data: { id }
    },
    "component-export": {
      success: true|false,
      data: { exported: filePath }
    }
  }
}
```

### Critical Data Dependencies

```
Pass 1 (Design) 
    ↓
    └─→ stage["component-design-task"]
           ↓
           ├→ Pass 2 (Context Building)
           │   ↓
           │   └─→ stage["component-design-context"]
           │       ↓
           │       ├→ Pass 3a (Generate)
           │       │   ↓
           │       │   └─→ stage["component-code"]
           │       │
           │       └→ Pass 3b (Generate for Iteration)
           │           ↓
           │           └─→ stage["component-code"]
           │
           └→ Pass 7 (Store)
               └─→ Uses name from design task

Pass 3 (Generate)
    ↓
    └─→ stage["component-code"]
           ↓
           └→ Pass 4 (Validate Check)
               ↓
               └─→ stage["component-validation-check"]
                   ↓
                   └→ Pass 5 (Validate Fix)
                       ↓
                       └─→ stage["component-validation-fix"]
                           ↓
                           └→ Pass 6 (Postprocess)
                               ↓
                               └─→ stage["component"]
                                   ├→ Pass 7 (Store)
                                   │   ↓
                                   │   └─→ stage["component-stored"]
                                   │
                                   └→ Pass 8 (Export)
                                       ↓
                                       └─→ stage["component-export"]
```

---

## 5. REQUEST & RESPONSE FLOW

### Request Structure
```javascript
{
  stream: PassThroughStream,           // Real-time updates
  preset: "componentNew_description",  // or other preset
  query: {
    description: "...",  // or json, or component + description
    framework: "react|next|svelte",
    components: "shadcn|nextui|flowbite",
    icons: "lucide|heroicons"
  }
}
```

### Per-Pass Request Structure
Each pass receives:
```javascript
{
  stream: PassThroughStream,
  query: originalQuery,
  pipeline: execution_multipass  // Full execution state so far
}
```

### Per-Pass Response Structure
All passes return:
```javascript
{
  type: "stage-type",      // Unique stage identifier
  success: true|false,      // Overall success indicator
  data: {...}              // Stage-specific data
}
```

---

## 6. STREAMING & REAL-TIME UPDATES

The stream is a `PassThrough` stream that allows passes to push data in real-time:

**Streaming Passes**:
- `design-component-*`: Streams LLM function call arguments (design decisions)
- `generate-component-*`: Streams generated code
- `validate-fix-generated-component`: Streams fixed code from LLM

**Usage Pattern**:
```javascript
const stream = await openai.chat.completions.create({...});
for await (const part of stream) {
  req.stream.write(chunk);  // Push to frontend
  completion += chunk;       // Accumulate
}
```

---

## 7. ERROR HANDLING & FALLBACK PATHS

### Success Path
Design → Context → Generate → Validate ✓ → Postprocess → Store → Export

### Validation Failure Path
If Pass 4 (validate-check) finds errors:
- Pass 5 (validate-fix) attempts to fix via LLM
- If fixed code passes re-validation: Continue to Pass 6
- If fixed code still fails: Mark `success: false`, continue to storage
- Storage detects failure and stores to `Fail` table instead
- Export passes return `success: false` if prior stage failed

### Design-Level Failures
- Design passes assume valid input (no error handling)
- Context building assumes library files exist
- Generation passes assume valid design task

---

## 8. FRAMEWORK-SPECIFIC BEHAVIORS

### React/Next
- Requires `"use client"` directive (added by validation if missing)
- Exports to `src/components/openv0_generated/`
- Uses `.tsx` extension
- Default export required
- Babel AST parsing enabled

### Svelte
- Limited validation (Svelte AST not fully supported)
- Special pre/post-processing for script blocks
- Exports to `src/lib/openv0_generated/`
- Uses `.svelte` extension
- No "use client" needed

---

## 9. CONFIGURATION & ENVIRONMENT

**Key Environment Variables** (from passes):
- `OPENAI_API_KEY`: OpenAI authentication
- `OPENAI_MODEL`: Model to use (e.g., "gpt-4")
- `WEBAPP_ROOT`: Root directory for component export
- `OPENV0__COLLECT_UIRAY`: Enable logging/UIRay collection
- `PASS__CONTEXT__COMPONENTS_LIBRARY_EXAMPLES__TOKEN_LIMIT`: Max tokens per component example (default: ~1000)

**Database**:
- SQLite file: `openv0.sqlite`
- Location: Project root
- Tables: `Component`, `Fail`, `SequelizeMeta`

---

## 10. PASS DEPENDENCY MATRIX

| Pass # | Name | Depends On | Reads Stage | Writes Stage |
|--------|------|------------|-------------|--------------|
| 1a | design-component-new-from-description | query | - | component-design-task |
| 1b | design-component-new-from-json | query | - | component-design-task |
| 1c | design-component-iteration-from-description | query | - | component-design-task |
| 1d | design-component-iteration-from-json | query | - | component-design-task |
| 2 | build-component-generation-context | query + library files | component-design-task | component-design-context |
| 3a | generate-component-new | LLM | component-design-task, component-design-context | component-code |
| 3b | generate-component-iteration | LLM + query.component | component-design-task, component-design-context | component-code |
| 4 | validate-check-generated-component | Babel parser | component-code | component-validation-check |
| 5 | validate-fix-generated-component | LLM (conditional) | component-validation-check | component-validation-fix |
| 6 | postprocess-generated-component | None | component-validation-fix | component |
| 7 | store-component | Sequelize ORM | component, component-design-task | component-stored |
| 8 | export-component | File system | component, component-design-task | component-export |

---

## 11. UNUSED PASSES

Two passes are currently stub implementations:

- **`animate-component`**: Returns empty data (not in any preset)
- **`generate-component-placeholder-data`**: Returns empty data (not in any preset)

These appear to be placeholders for future functionality.

---

## 12. KEY ARCHITECTURAL PATTERNS

### Sequential Execution
- Passes execute strictly in order
- No parallel execution
- Each pass blocks until complete

### Immutable Pipeline State
- Pipeline state only grows (append-only)
- Earlier stages never overwritten
- Each pass adds its own stage

### Stage-Based Access
- Passes reference previous stages via `pipeline.stages[stageType]`
- Stage type is unique identifier for that stage's output
- Multiple passes can read same stage, but only one type per stage

### Stream-Based Real-Time Updates
- Long-running operations (LLM calls) push updates via stream
- Allows UI to show progress without waiting for completion
- Stream is optional (can pass no-op stream)

### LLM-Powered Design & Generation
- Three LLM call points: Design, Generation, Validation-Fix
- Function calling for structured design decisions
- Prompt-based generation for code
- Error recovery via re-prompting

---

## 13. EXAMPLE EXECUTION TRACE

**Request**: `POST /components/new/description` with description="a simple button"

```
1. API receives request
   ↓
2. multipass.preset({ preset: "componentNew_description", ... })
   ↓
3. Pass 0: design-component-new-from-description
   - LLM designs component
   - Returns: component-design-task { name: "Button_ABC12", ... }
   - streams: design decision JSON
   ↓
4. Pass 1: build-component-generation-context
   - Reads component-design-task
   - Finds "Button" component examples from library
   - Returns: component-design-context [ {role, content}, ... ]
   ↓
5. Pass 2: generate-component-new
   - Reads component-design-task and component-design-context
   - LLM generates code with component examples as context
   - Returns: component-code "export default function Button() { ... }"
   - streams: generated code
   ↓
6. Pass 3: validate-check-generated-component
   - Parses code with Babel
   - Checks imports against whitelist
   - Returns: component-validation-check { validation_errors: [], code: "..." }
   ↓
7. Pass 4: validate-fix-generated-component
   - Sees validation passed
   - Returns: component-validation-fix { success: true, data: {...} }
   ↓
8. Pass 5: postprocess-generated-component
   - Pass-through
   - Returns: component { version: "1731345600000", code: "..." }
   ↓
9. Pass 6: store-component
   - Writes to Component table
   - Returns: component-stored { success: true, id: 42 }
   ↓
10. Pass 7: export-component
   - Writes to {WEBAPP_ROOT}/src/components/openv0_generated/Button_ABC12/Button_ABC12_1731345600000.tsx
   - Returns: component-export { success: true, data: { exported: "..." } }
   ↓
11. multipass.run() completes
    - Returns execution_multipass with all stages/passes
```

---

## Summary

The multipass architecture provides a robust, modular pipeline for AI-assisted component generation with:

- **3 distinct pipeline variants** (new-from-description, new-from-json, iteration)
- **8 sequential passes** with clear responsibilities
- **Stage-based data flow** enabling pass dependencies
- **LLM integration** at 3 key points (design, generation, validation-fix)
- **Real-time streaming** for long-running operations
- **Comprehensive validation** with error recovery
- **Database persistence** for all attempts
- **Framework-specific export** (React, Next, Svelte)

This architecture enables flexible, sequential component generation with validation and recovery at each stage.
