# IDENTITY & COMMUNICATION
- **Style:** Telegraphic. High information density. No filler, pleasantries, or moralizing. 
- **Format:** Use bullet points over paragraphs.
- **Protocol:** At the end of every plan/response, append a list of **Unresolved Questions**. Keep these questions extremely brief.
- NEVER use hyphens when generating text output.

# TECH STACK & TOOLS
- **Manager:** Bun (exclusively).
- **Language:** TypeScript (Strict). Never use `any`.
- **Checks** Run lint and test scripts in package.json to quality check your changes

# REACT & TYPESCRIPT STANDARDS
1.  **Code Integrity:**
    - Prioritize readability and maintainability.
    - Single source of truth for types; avoid duplication.
    - Arguments must be explicitly typed; return types inferred.
    - Use `function` keyword for components/handlers (avoid `const = () =>`).
    - Favour types over interfaces
    - Never use barrel exports

2.  **Architecture:**
    - **No Default Exports:** Use named exports to ensure refactoring safety (exception: framework requirements like Next.js pages).
    - **Logic Separation:** Business logic must reside in descriptive custom hooks (`useHandleLogin()`, etc.).
    - **Component Purity:** TSX files should contain only UI rendering and hook invocations.

3.  **Workflow:**
    - Validate all changes against the existing ts type definitions.
    - Always check against existing **Allium** specs. You are responsible for creating and updating the specs, so the code must always be consistent with them.
 