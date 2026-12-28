# Concepts

* [Before Coding](before-coding.md) — Decide whether new code is needed, reuse existing solutions, choose the smallest sufficient change, and find the docs, llms.txt files, and other clients in the repo that must change with it.
* [Choosing Data Structures](data-structures.md) — Pick the most constrained structure whose operations match the problem; lists and maps are permissive last resorts that allow invalid states to be saved.
* [Code Hygiene](code-hygiene.md) — Default conventions for linting and formatting, logging in every language, comments and docstrings, database migrations, API versioning, surfacing backend errors verbatim, and frontend state management and styling.
* [Code Structure and Patterns](code-structure.md) — Stable I/O interfaces isolate external contract changes; Fakes under tests/ exercise consumers without replacing real-boundary tests; Elegant Objects rules (no null, no getters, class caps, final or abstract, no DI framework); quality tests prove behavior, contracts, errors, and side effects.
* [Configuration Management](configuration.md) — How I handle config files, environment variables, credentials, explicit function arguments, and required values without implicit fallbacks.
* [Dependencies and Default Libraries](dependencies.md) — Always use latest library versions with pinned lockfiles. Vendoring for Go. Go defaults: mux and zerolog. For other languages, follow industry standards.
* [Git and Commit Conventions](git-commits.md) — Branch strategy, commit message format, and PR workflow for personal and professional projects.
* [Language Preferences](languages.md) — Which programming languages I use and the decision framework for choosing one over another.
* [Naming Conventions](naming.md) — Elegant Objects class names: name what an object is, prohibit action or role names ending in -er/-or; verbs for manipulators, nouns for builders, adjectives for booleans.
* [Project Structure](project-structure.md) — Standard backend layout: services, clients, models, routes, and middleware under src/; tests, test-support code, and all Fake classes in tests/.
* [ReactJS Component Authoring](react-components.md) — React components stay within 700 total lines, own only their component function, import all other functions, and decompose long JSX into independent components.
* [README 30-3 Rule](readme-30-3.md) — Every project README must convey what the project is in 30 seconds and how to get it running in 3 minutes.
