# 24Client Agent & Contributor Guidelines

Shared engineering, branching, and maintenance rules for all repositories in the **24Client** GitHub organization. Machine-specific build/deployment rules (local paths, JDK locations, cache redirection, test-before-commit workflow) live in each developer's local workspace `AGENTS.md`, not here.

## Platform & Code Standards
- **Target platform:** Minecraft `1.8.9` on **Ornithe** (uses Ornithe Feather mappings, NOT Forge MCP or modern Yarn).
- **Stonecutter compatibility:** Inspect `stonecutter.gradle.kts` / `./gradlew projects` before editing, switch the active Stonecutter version to `1.8.9` where applicable, and preserve all existing `//?` preprocessor blocks cleanly.
- **OneConfig / OneClient patterns:** Follow the exact OneConfig config, HUD, and UI patterns already used in the host repository. Do not invent legacy OneConfig v0 annotations when the repository uses the newer API.
- **Language & naming:** Use American English for code identifiers and match the host repository's conventions (or localization files) for user-facing strings.
- **Concise, user-focused UI copy:** Config titles, descriptions, and tooltips are part of a public mod for general players. Keep them short, plain, and focused strictly on what the setting does (matching the tone and brevity of existing options in the host mod). Never include internal implementation details (APIs, Mixins, fallbacks, culling internals), references to other clients or user prompts (e.g. "Lunar max"), or info already shown by the UI control itself (such as slider min/max bounds).
- **Build & test verification:** Run the `1.8.9` Gradle build (`:1.8.9:build`) and fix all compiler, Mixin, Detekt/Checkstyle/lint, and test errors until the build succeeds cleanly. Add unit tests where practical for non-trivial logic.
- **Versioning (forks vs. custom standalone mods):**
  - **Forks (mods with an `upstream` remote):** Keep `mod.version` (`stonecutter.properties.toml` / `gradle.properties`) identical to the upstream release so upstream drift stays obvious and rebases remain conflict-free.
  - **Custom standalone mods (no `upstream` remote):** Increment `mod.version` semantically (`MAJOR.MINOR.PATCH` — minor bump for new features, patch bump for fixes/tuning) on each update, and keep the version and built JAR filename in `MODS.md` up to date.

## Git, Branches & Repository Hygiene
- **Official forks & attribution:** Every modified open-source mod must be forked officially from upstream into the `24Client` organization (`upstream` = official upstream repository, `origin` = `24Client` fork). Do not strip upstream attribution, licenses, or unmodified documentation.
- **Feature branches & clean commits:**
  - Keep custom work on a dedicated feature branch (e.g. `feat/<name>` or `custom/<name>`), pushing only the custom feature branch to `origin` (for non-GitHub mirrors like Codeberg, also mirror the upstream base branch such as `1.8.9`), and set the fork's GitHub default branch to that custom feature branch (standalone mods stay on `main`).
  - Squash iterative fixups into one clean, descriptive commit per logical feature before finalizing.
- **Keep `PROMPT.md` accurate:** Each modded repository maintains a root `PROMPT.md` recording the final feature specification (never include personal/machine-specific paths, environment notes, or chat chatter).
- **Zero local leaks:** Before committing or pushing, ensure no local paths, user directories, credentials, or stray build artifacts (`build/`, `.gradle/`, compiled `.jar` files) are tracked or referenced.
- **Keep `MODS.md` up to date:** Whenever a mod is added, updated, rebased, or retired, update `MODS.md` in `24Client/.github` (both the overview table—base version, base commit, branch, last updated date, built JAR filename, and feature summary—and the mod's detail section including head commit and feature notes). `profile/README.md` syncs automatically from `MODS.md` via GitHub Actions.

## Updating an Existing Fork Against Upstream
When updating an already-modded fork to a newer upstream release:
1. Fetch the latest updates from `upstream`.
2. Inspect the new upstream commits:
   - If upstream reimplemented and obsoleted the custom feature, report this and await confirmation before retiring the fork (if retired, remove its entry from `MODS.md`).
   - Otherwise, rebase the custom feature branch onto the latest upstream base branch (`main`, or `1.8.9` where upstream targets a dedicated version branch).
3. If rebase conflicts occur, assess critically: resolve cleanly while preserving the feature, or if upstream changed significantly enough that conflict resolution is brittle, read `PROMPT.md` and reimplement cleanly on top of the latest upstream commit.
4. Verify `:1.8.9:build` and tests pass cleanly.
5. Keep `PROMPT.md` up to date and update `MODS.md` in `24Client/.github` with the new upstream base version, base commit, head commit, last updated date, built JAR filename, and feature notes.
