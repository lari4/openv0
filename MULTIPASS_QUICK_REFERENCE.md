# Multipass Quick Reference

## Pipeline Entry Points

```
POST /components/new/description     → componentNew_description preset
POST /components/new/json            → componentNew_json preset
POST /components/iterate/description → componentIterate_description preset
```

## Pass Chain (All Presets Follow Same Flow After Design)

```
DESIGN PHASE (1 of 4)
├─ design-component-new-from-description   [if: new from text]
├─ design-component-new-from-json          [if: new from JSON]
├─ design-component-iteration-from-description [if: iteration from text]
└─ design-component-iteration-from-json    [if: iteration from JSON]
    ↓ outputs: component-design-task
    
CONTEXT PHASE (2 of 4)
├─ build-component-generation-context
    ├─ reads: component-design-task
    ├─ reads: library files (components + icons)
    └─ outputs: component-design-context
    ↓
    
GENERATION PHASE (3 of 4)
├─ generate-component-new               [if: new component]
├─ generate-component-iteration         [if: iteration]
    ├─ reads: component-design-task
    ├─ reads: component-design-context
    └─ outputs: component-code
    ↓
    
VALIDATION PHASE (4 of 4)
├─ validate-check-generated-component
│   ├─ reads: component-code
│   └─ outputs: component-validation-check
│       ↓
├─ validate-fix-generated-component
│   ├─ reads: component-validation-check
│   ├─ if failed: calls LLM to fix
│   └─ outputs: component-validation-fix
│       ↓
├─ postprocess-generated-component
│   ├─ reads: component-validation-fix
│   └─ outputs: component
│       ├─ PARALLEL (both happen):
│       ├─ store-component
│       │   ├─ reads: component
│       │   ├─ reads: component-design-task
│       │   ├─ writes: SQLite database
│       │   └─ outputs: component-stored
│       │
│       └─ export-component
│           ├─ reads: component
│           ├─ reads: component-design-task
│           ├─ writes: filesystem
│           └─ outputs: component-export
```

## Core Data Flow

| Stage | Type | Shape |
|-------|------|-------|
| component-design-task | object | `{ name, description: {user, llm}, icons?, components? }` |
| component-design-context | array | `[{role: "user", content: "..."}]` |
| component-code | string | Raw TypeScript/Svelte code |
| component-validation-check | object | `{ validation_errors: [], code }` |
| component-validation-fix | object | `{ validation_errors: [], code }` |
| component | object | `{ version: timestamp, code }` |
| component-stored | object | `{ id: dbId }` |
| component-export | object | `{ exported: filepath }` |

## LLM Integration Points

1. **Design Phase**: Function calling to structure design decisions
2. **Generation Phase**: Prompt-based code generation
3. **Validation Fix Phase**: Re-prompting to fix validation errors

## Key File Locations

```
/server/modules/multipass/
├─ index.js                          # Orchestrator
├─ presets/index.js                  # Preset definitions
└─ passes/
   ├─ design-component-*/            # 4 design variants
   ├─ build-component-generation-context/
   ├─ generate-component-*/          # 2 generation variants
   ├─ validate-check-generated-component/
   ├─ validate-fix-generated-component/
   ├─ postprocess-generated-component/
   ├─ store-component/
   ├─ export-component/
   │  ├─ export_react.js
   │  ├─ export_svelte.js
   │  └─ export_next.js
   └─ [unused] animate-component/, generate-component-placeholder-data/
```

## Framework-Specific Export Paths

| Framework | Export Path | Extension | Notes |
|-----------|-------------|-----------|-------|
| React | `src/components/openv0_generated/` | `.tsx` | Requires "use client" |
| Next | `src/components/openv0_generated/` | `.tsx` | Requires "use client" |
| Svelte | `src/lib/openv0_generated/` | `.svelte` | Limited validation |

## Validation Checks

1. Import cleanup (unused imports)
2. "use client" declaration (React/Next)
3. Missing imports (used elements)
4. Illegal imports (against whitelist)
   - General: axios, zod, date-fns
   - Framework: react, next, formik, yup
   - Library-specific: From metadata
   - Icons: From icons library

## Error Recovery

- **Validation Fail**: Pass 5 (validate-fix) calls LLM to fix code
- **LLM Fix Success**: Continues to next passes
- **LLM Fix Failure**: Stores to `Fail` table, still exports (for review)
- **Design/Context Fail**: Stops execution (no recovery)

## Database Tables

```sql
Component {
  id, name, version, description, framework,
  components, icons, code, query, logs
}

Fail {
  id, timestamp, query, logs
}
```

## Environment Variables

```bash
OPENAI_API_KEY                                    # OpenAI auth
OPENAI_MODEL                                      # Model to use
WEBAPP_ROOT                                       # Export destination
OPENV0__COLLECT_UIRAY                            # Enable UIRay logging
PASS__CONTEXT__COMPONENTS_LIBRARY_EXAMPLES__TOKEN_LIMIT  # Max tokens per example
```

## Testing

Run test mode: `npm test _test.multipass.js`

See `/server/_test.multipass.js` for example requests:
- New component from description
- New component from JSON
- Component iteration

