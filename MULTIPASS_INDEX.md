# OpenV0 Multipass Architecture - Complete Documentation Index

## Document Overview

This folder contains comprehensive documentation of the OpenV0 multipass architecture - a sophisticated AI-powered component generation pipeline.

### Generated Documentation Files

1. **MULTIPASS_ARCHITECTURE.md** (21 KB)
   - Complete technical reference
   - Detailed analysis of each pass
   - Data flow documentation
   - Error handling mechanisms
   - Environment configuration
   - 13 comprehensive sections covering all aspects

2. **MULTIPASS_QUICK_REFERENCE.md** (5.3 KB)
   - Quick lookup guide
   - Pipeline entry points
   - Pass chain visualization
   - Core data structures
   - Framework-specific behaviors
   - Database and environment info

3. **MULTIPASS_VISUAL_DIAGRAM.txt** (40 KB)
   - ASCII art flow diagram
   - Complete visual pipeline
   - Pass dependencies
   - Data transformations
   - Error recovery paths
   - Framework-specific behaviors

---

## Quick Navigation

### If you need...

**A quick overview**: Start with MULTIPASS_QUICK_REFERENCE.md

**The complete technical details**: Read MULTIPASS_ARCHITECTURE.md

**Visual understanding**: View MULTIPASS_VISUAL_DIAGRAM.txt

**Understanding specific passes**: Jump to section 3 in MULTIPASS_ARCHITECTURE.md

**Data flow between stages**: See section 4 in MULTIPASS_ARCHITECTURE.md

**API endpoints**: Section 1 in MULTIPASS_ARCHITECTURE.md

**Error handling details**: Section 7 in MULTIPASS_ARCHITECTURE.md

---

## Architecture Summary

### Core Concept
The multipass system orchestrates AI-powered component generation through **8 sequential passes** that transform user input into production-ready UI components.

### Three Pipeline Variants
1. **componentNew_description**: Generate new component from text
2. **componentNew_json**: Generate new component from JSON
3. **componentIterate_description**: Update existing component

### Four Phases
1. **Design** (LLM): Plan component structure and dependencies
2. **Context** (RAG): Retrieve relevant library examples
3. **Generation** (LLM): Write component code
4. **Validation** (Static + LLM): Ensure code quality and fix errors

### Key Features
- Real-time streaming of progress to frontend
- LLM-powered design, generation, and error recovery
- Comprehensive validation with automatic fixing
- Database persistence of all attempts
- Framework-specific export (React, Next, Svelte)

---

## Source Code Locations

```
/server/modules/multipass/
├─ index.js                                    # Orchestrator (main entry point)
├─ presets/index.js                           # Pipeline presets (3 variants)
└─ passes/
   ├─ design-component-*/                     # 4 design pass variants
   ├─ build-component-generation-context/     # RAG context building
   ├─ generate-component-*/                   # 2 generation variants
   ├─ validate-check-generated-component/     # Static validation
   ├─ validate-fix-generated-component/       # LLM-based error recovery
   ├─ postprocess-generated-component/        # Post-processing (future use)
   ├─ store-component/                        # Database persistence
   └─ export-component/                       # Filesystem export
      ├─ export_react.js
      ├─ export_svelte.js
      └─ export_next.js

/server/api.js                                # API routes triggering pipelines
/server/_test.multipass.js                    # Test examples
```

---

## Entry Points

### HTTP API
- `POST /components/new/description` - Generate from text
- `POST /components/new/json` - Generate from JSON
- `POST /components/iterate/description` - Update component

### Programmatic
- `multipass.preset(req)` - Execute preset pipeline
- `multipass.run(req)` - Execute custom pass sequence

---

## Key Data Structures

### Pipeline Request
```javascript
{
  stream: PassThroughStream,          // Real-time updates
  preset: "componentNew_description", // Pipeline variant
  query: {
    description: "...",               // or json, or component
    framework: "react|next|svelte",
    components: "shadcn|nextui|...",
    icons: "lucide|heroicons|..."
  }
}
```

### Pipeline State
```javascript
execution_multipass = {
  passes: {
    [passName]: { index, response }
  },
  stages: {
    "component-design-task": { success, data },
    "component-design-context": { success, data },
    "component-code": { success, data },
    "component-validation-check": { success, data },
    "component-validation-fix": { success, data },
    "component": { success, data },
    "component-stored": { success, data },
    "component-export": { success, data }
  }
}
```

---

## Pass Reference Table

| # | Pass | Phase | Input | Output | LLM | Notes |
|---|------|-------|-------|--------|-----|-------|
| 1 | design-component-* | Design | query | component-design-task | Yes | 4 variants |
| 2 | build-component-generation-context | Context | design-task | design-context | No | RAG retrieval |
| 3 | generate-component-* | Generate | design-task, context | component-code | Yes | 2 variants |
| 4 | validate-check-generated-component | Validate | component-code | validation-check | No | Static checks |
| 5 | validate-fix-generated-component | Validate | validation-check | validation-fix | Yes | Error recovery |
| 6 | postprocess-generated-component | Post | validation-fix | component | No | Currently pass-through |
| 7 | store-component | Output | component | component-stored | No | SQLite persistence |
| 8 | export-component | Output | component | component-export | No | Filesystem write |

---

## Validation Rules

### Checks Performed
1. Import cleanup (remove unused)
2. "use client" declaration (React/Next)
3. Missing imports (all JSX elements)
4. Illegal imports (against whitelist)

### Allowed General Imports
- axios, zod, date-fns

### Framework-Specific Imports
- React/Next: react, next, formik, yup
- Svelte: svelte only

### Dynamic Imports
- Component library imports (from metadata)
- Icon imports (from metadata)

---

## Error Handling

### Validation Failure Path
1. Static validation fails in Pass 4
2. Pass 5 formats errors for LLM
3. LLM attempts to fix code
4. Re-validate fixed code
5. If successful: continue to export
6. If still failing: store to Fail table, export for review

### Design/Context Failures
- No automatic recovery
- Stops execution immediately
- Would not reach storage phase

---

## Database

### Tables
- `Component`: Successful generations
  - Fields: id, name, version, description, framework, components, icons, code, query, logs
- `Fail`: Failed generations
  - Fields: id, timestamp, query, logs

### Storage Logic
- `success=true` → Component table
- `success=false` → Fail table

---

## Environment Variables

```bash
OPENAI_API_KEY                                      # OpenAI authentication
OPENAI_MODEL                                        # Model (e.g., gpt-4)
WEBAPP_ROOT                                         # Export destination
OPENV0__COLLECT_UIRAY                             # Enable UIRay logging
PASS__CONTEXT__COMPONENTS_LIBRARY_EXAMPLES__TOKEN_LIMIT  # Token budget per component
```

---

## Framework Support

### React
- Export: `src/components/openv0_generated/`
- Extension: `.tsx`
- Requires: "use client" directive
- Validation: Full (Babel AST)

### Next.js
- Export: `src/components/openv0_generated/`
- Extension: `.tsx`
- Requires: "use client" directive
- Validation: Full (Babel AST)

### Svelte
- Export: `src/lib/openv0_generated/`
- Extension: `.svelte`
- Requires: None
- Validation: Limited (custom)

---

## Testing

To test the multipass system:

```bash
# Run test file
node /server/_test.multipass.js

# Examples in test file:
# - New component from description
# - New component from JSON (commented)
# - Component iteration (commented)
```

---

## Component Library Support

### Components
- shadcn
- nextui
- flowbite

### Icons
- lucide
- heroicons

Library documentation loaded from:
- `/library/components/{framework}/{components}/dump.json`
- `/library/icons/{icons}/metadata.json`

---

## Performance Considerations

### Token Management
- Context building limits examples per component
- Token limit controlled by: `PASS__CONTEXT__COMPONENTS_LIBRARY_EXAMPLES__TOKEN_LIMIT`

### Streaming
- Real-time updates via PassThrough stream
- Reduces perceived latency for long operations
- Design, Generation, and Fix phases support streaming

### LLM Calls
- Pass 1: Design decision (function calling)
- Pass 3: Code generation (prompt-based)
- Pass 5: Error recovery (conditional prompt-based)

---

## Future Extensions

### Planned/Stubbed Passes
- `animate-component`: Component animation support
- `generate-component-placeholder-data`: Dynamic data generation

### Postprocess Possibilities
- Code formatting/prettification
- Additional optimizations
- Component prop type generation

---

## Troubleshooting

### Component Won't Generate
- Check `OPENAI_API_KEY` is set
- Verify `OPENAI_MODEL` is valid
- Ensure library files exist in `/library/`

### Validation Keeps Failing
- Check framework is one of: react, next, svelte
- Verify no disallowed imports are used
- Check JSX element names are properly imported

### Export Not Working
- Verify `WEBAPP_ROOT` is set correctly
- Check write permissions in export directory
- Ensure file system is writable

### Components in Database But Not Exported
- Check component store was successful (Pass 7)
- Verify export path exists or can be created
- Check for file system errors in logs

---

## Architecture Decisions

### Sequential vs Parallel
- Passes execute sequentially for clear data flow
- No parallel execution to maintain state consistency

### Immutable State
- Pipeline state only grows (append-only)
- Each pass adds its own stage
- Earlier stages never overwritten

### Stage-Based Data Access
- Passes reference stages by type, not pass number
- Enables flexibility in pipeline composition
- Multiple passes can read same stage

### LLM Integration Points
- Limited to critical decisions (design, generation, fix)
- Reduces cost and latency
- Strategic error recovery

---

## References

### Related Files
- `/server/api.js` - API endpoints
- `/server/_test.multipass.js` - Test examples
- `/library/` - Component and icon libraries
- `openv0.sqlite` - Generated components database

### Key Dependencies
- OpenAI API
- Sequelize (database ORM)
- Babel (AST parsing)
- import-fixer (import cleanup)
- tiktoken (token counting)

---

## Document Version

Generated: November 11, 2025
Scope: Complete multipass architecture analysis
Comprehensiveness: Very Thorough

---

## How to Use These Documents

1. **First Time**: Read MULTIPASS_QUICK_REFERENCE.md (5 min)
2. **Understanding Flows**: View MULTIPASS_VISUAL_DIAGRAM.txt (10 min)
3. **Deep Dive**: Read MULTIPASS_ARCHITECTURE.md sections as needed
4. **Development**: Reference specific sections from MULTIPASS_ARCHITECTURE.md

---

For detailed information on any specific aspect, refer to the appropriate section in MULTIPASS_ARCHITECTURE.md.
