# Architecture Decision Log

This document records the major design and architectural decisions that shape the **revex** project, structured as Architecture Decision Records (ADRs).

---

## Goals
The project should:
- Be easy to understand for beginners.
- Require minimal external dependencies (preferring the Python standard library).
- Work entirely offline.
- Preserve learner work during software updates.
- Allow future content expansion.

## Design Philosophy
- **Prefer:** Explicitness, simple files, discoverable structure, and local ownership of data.
- **Avoid:** Hidden state, unnecessary abstractions, and premature complexity.

---

## ADR 1: Project Naming Conventions
* **Status:** Accepted
* **Context:** The original naming (`review` for the CLI and package name, and `.review` for the state directory) was highly generic. It did not clearly distinguish itself from standard code review, peer review, or spaced repetition cards, and risked collisions with other tools in a developer's path.
* **Decision:** 
  - Rename the project package, CLI command, and imports to `revex` (Short for "Review Exercises").
  - Rename the local application state directory to `.user_data` to clarify that it contains user progress, settings, and local cache.
* **Consequences:** 
  - Provides a distinct, memorable command-line identity (`revex`).
  - Makes user state location explicit and self-documenting.

---

## ADR 2: Separation Between Code and Content
* **Status:** Accepted
* **Context:** Putting course content directly inside application source files makes content updates difficult to ship without risking breaking application logic, and complicates packaging.
* **Decision:** 
  - Strictly isolate application logic inside [src/revex/](../src/revex) from exercise content inside [content/](../content).
* **Consequences:**
  - Content can evolve independently of CLI code.
  - Simplifies distribution and downstream packaging.

---

## ADR 3: Workspace Model
* **Status:** Accepted
* **Context:** If learners edit exercise files directly in the package directory, updating the platform/course material will overwrite their work or trigger git merge conflicts.
* **Decision:** 
  - Establish a separate `/workspace` directory. 
  - Learners never edit files inside `content/`; exercises are copied into the workspace for editing.
* **Consequences:**
  - System updates never overwrite user solutions.
  - Learners can experiment freely in an isolated environment.

---

## ADR 4: Manifest as Source of Truth
* **Status:** Accepted
* **Context:** The application needs a robust, fast way to discover exercises, map their IDs to filesystem paths, and know the release version without scanning the entire disk or parsing python modules at start.
* **Decision:** 
  - Maintain a centralized [manifest.json](../content/manifest.json) in the `content/` folder as the authoritative registry of content.
* **Consequences:**
  - Keeps content discovery separated from content execution/loading.
  - Fast, centralized lookup of exercise attributes (id, group, difficulty, path).

---

## ADR 5: Workspace Synchronization & File Selection
* **Status:** Accepted
* **Context:** Copying the entire exercise directory (including `solution.py` and `validate.py`) directly to the learner's workspace would expose answers locally and clutter their view. We also need a structured directory layout in the workspace.
* **Decision:**
  - The `revex sync` process only copies `exercise.pytxt` (renamed to `<exercise_name>.py`) and the localized problem markdown file (renamed to `README.md`) to the workspace.
  - Workspace folders are organized as `workspace/<group_name>/<padded_id>-<exercise_name>/`.
  - `solution.py` and `validate.py` are strictly excluded from copying.
* **Consequences:**
  - Prevents solution leakage and preserves a clean, focused workspace.
  - Groups exercises by module (e.g. `workspace/primitives/0101-basic_type_hints/basic_type_hints.py`).

---

## ADR 6: Terminal Markdown Rendering
* **Status:** Accepted
* **Context:** Learners need to read exercise descriptions. Having to manually browse markdown files can be friction. 
* **Decision:**
  - Provide a CLI command `revex view <id>` (and `revex view next`) that renders problem descriptions in the console.
  - Integrate with the system-level markdown previewer `glow`. If not installed, provide helper install commands for the host OS.
* **Consequences:**
  - Keeps learners in their terminal/editor workflow.
  - Relies on system `glow` dependency, requiring fallback detection logic.

---

## ADR 7: Progress Storage Format
* **Status:** Accepted
* **Context:** We need a way to track completed exercises. SQLite offers querying power, but adds dependencies and database migration complexity.
* **Decision:**
  - Store progress as JSON in `.user_data/progress.json`.
* **Consequences:**
  - Human-readable, easy to backup, zero-dependency, and extremely simple to serialize.
  - Can transition to SQLite if requirements become significantly complex.

---

## ADR 8: Validation Pipeline Architecture
* **Status:** Accepted
* **Context:** Validation needs to check both syntax rules (e.g., did they write a type hint instead of standard assignments) and actual type accuracy.
* **Decision:**
  - Split validation into a multi-stage pipeline: a main orchestrator runner, an AST structural validator, and a Pyright static type checker.
* **Consequences:**
  - Separation of concerns: each validation step remains focused.

---

## ADR 9: Language Setting Changes Impact
* **Status:** Rejected (Proposed update of existing workspace files)
* **Context:** If a learner changes their language preference, we could update all existing workspace `README.md` files to the new language.
* **Decision:** 
  - Rejected. Changing language settings only affects newly synchronized exercises. Existing workspace `README.md` files are left unmodified.
* **Consequences:**
  - Avoids overwriting any custom notes or annotations the user might have made in their workspace markdown files.

---

## ADR 10: Declarative Validation Specifications
* **Status:** Accepted (Supercedes/Refactors exercise-specific `validate.py` design)
* **Context:** Writing a custom `validate.py` script for every exercise creates excessive boilerplate, especially for simple variable annotation exercises.
* **Decision:**
  - Prefer declarative validation metadata defined within the exercise's `data.json` under a `"validation"` key (e.g. mapping variable names to expected types).
  - Custom `validate.py` files remain supported as an optional escape hatch for complex logic.
* **Consequences:**
  - Drastically reduces boilerplate for curriculum content authors.
  - Centralizes AST verification logic, making it easier to scale and maintain.

---

## ADR 11: Pyright Diagnostics to Hint Translation
* **Status:** Pending
* **Context:** We need to translate Pyright's static analysis output into user-friendly, localized hints.
* **Decision:** 
  - Postponed to evaluate if declarative AST validation in ADR 10 covers the majority of simple cases, rendering complex Pyright mapping logic unnecessary.

---

## ADR 12: Separation of CLI Presentation from Core Domain Logic
* **Status:** Accepted
* **Context:** A flat package layout where business/domain services are mixed with argument parsing and terminal IO print operations leads to a monolithic entry point, circular imports, and complex testing requirements.
* **Decision:**
  - Separate the codebase into two distinct layers:
    1. **Presentation Layer (`revex.cli`):** Handles `argparse` configuration and subcommand routing/console rendering formatting.
    2. **Domain/Business Logic Layer (`revex.core`):** Contains `models/`, `services/`, and `validators/`. These files must remain strictly unaware of terminal outputs, returning Pydantic models or raising exceptions.
* **Consequences:**
  - Prevents console printing logic from cluttering core algorithms.
  - Allows easy unit testing of core services by mocking function arguments without capturing console standard outputs.
  - Isolates presentation frameworks (like CLI vs. future web interfaces) from the underlying domain logic.

---

## ADR 13: Error Recovery for Corrupt Files
* **Status:** Accepted
* **Context:** If a configuration file (`config.toml`) or progress tracking file (`progress.json`) exists but contains malformed or corrupted data, we need a standardized recovery flow. Automatically overwriting it risks silent user data loss and masks serialization bugs, while crashing with a raw traceback is poor user experience.
* **Decision:**
  - The core domain services will raise a clean domain exception (e.g., `ConfigError` or a standard exception class) when reading malformed/corrupted files.
  - The CLI presentation layer will catch these exceptions, display a clear user-facing error message identifying the file path, and instruct the user how to fix it or suggest running a clean reset (e.g. `revex init` or deleting the file).
* **Consequences:**
  - Prevents silent loss of user settings and progress.
  - Preserves traceability of data-corruption bugs.
  - Keeps the domain layer free of presentation-level assumptions.

---

## ADR 14: Decoupled Synchronization Reporting
* **Status:** Accepted
* **Context:** During workspace synchronization (`revex sync`), the system needs to report to the user what exercises were added, skipped, or failed. Printing directly to the console from the domain synchronizer service violates the separation of concerns (ADR 12).
* **Decision:**
  - The synchronization service (`sync.py`) will return a structured data model (e.g., `SyncSummary`) containing the lists or counts of exercises added, skipped, or failed.
  - The CLI commands layer will format and display this summary to the user.
* **Consequences:**
  - Ensures full compliance with ADR 12 (Separation of CLI Presentation from Core Domain Logic).
  - Simplifies unit testing of the synchronization service by letting assertions check the returned object rather than mocking stdout.
  - Provides flexibility to support quiet flags, JSON formatting, or alternate presentation layers (e.g., a GUI or web frontend).

---

## ADR 15: Web-First Pivot and Deprecation of CLI Learner Workflow
* **Status:** Accepted
* **Context:**
  The original revex learner workflow relied on terminal commands (`revex init`, `revex sync`), local workspace directories (`workspace/`), external text editors, and terminal markdown preview tools (`glow`). In practice, this imposed significant friction on learners (directory navigation, editor configurations, external markdown viewers, and manual sync commands) while complicating validation feedback and hint presentation across multiple terminal windows.

  A browser-based Web Playground prototype demonstrated superior ergonomics: a zero-setup interactive environment featuring split-pane exercise guidance, chromeless Monaco code editing with type-hint macro shortcuts, and instantaneous feedback across AST structural and Pyright static checks.
* **Decision:**
  1. **Web as Primary Learner Interface:** Establish the Web Playground (Vite SPA + Monaco + FastAPI backend serving the application and validation API) as the official primary learner workflow and interface for `revex`.
  2. **Deprecation of CLI Learner Workflow:** Formally deprecate and freeze the CLI learner workflow (`revex init`, `revex sync`, and `workspace/` management). No new learner-facing features or workflows will be added to the CLI workspace system.
  3. **Retained Role of the CLI:** Retain the CLI solely for local development and regression test verification (e.g., developer smoke tests, automated test runners, and validation diagnostics). The CLI does not provide curriculum authoring tooling.
  4. **UI-Independent Core Domain:** The core validation and curriculum domain (`src/revex/core/`, including manifest loading, exercise data models, AST validators, and Pyright static checks) remains strictly independent of presentation layers, upholding ADR 12. Both the developer CLI runner and the FastAPI web service interact with the same underlying domain services.
  5. **Local-First, Single-User Boundary:** Constrain application scope strictly to a local-first, single-user model. User progress and preferences are persisted locally in `.user_data/progress.json` and cached in the browser via `localStorage`.
  6. **Deferral of Multi-Tenant Cloud and OIDC Infrastructure:** Explicitly defer and reject multi-tenant cloud hosting, OIDC identity provider flows (such as Authelia/Authentik/GitHub SSO), and remote database infrastructure (e.g., multi-tenant SQLite WAL or cloud DBs) described in early web RFC concepts. The server runs locally on the learner's machine (e.g., `revex serve`).
* **Consequences:**
  - Dramatically lowers the onboarding barrier for learners, requiring only a web browser without manual workspace folder management.
  - Eliminates maintenance overhead for complex filesystem synchronization, workspace directory conflict handling, and terminal markdown viewer integrations.
  - Preserves offline capability, speed, and privacy in alignment with the project's core design philosophy.
  - Validates and preserves the clean separation of concerns established in ADR 12 by decoupling core verification logic from presentation.
  - Retains a lightweight CLI for developer convenience and CI regression testing without expanding into redundant authoring or learner tooling.

