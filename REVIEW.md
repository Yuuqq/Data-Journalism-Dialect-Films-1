# Code Review Report: Data-Journalism-Dialect-Films

## 1. Architecture and Code Organization Quality

**Overall impression:** The project is well-organized for a standalone data journalism piece. The separation of data processing scripts (`scripts/`), pre-calculated data assets (`data/`), and frontend visualization (`frontend/`) is clear and logical. The build process uses `esbuild` to bundle frontend assets, which is a good modern approach.

### Findings

*   **[MEDIUM] Component Coupling in Frontend (frontend/js/)**
    *   **Impact:** Files like `frontend/js/scenes/scene_waves.js` (>1700 lines) and `frontend/js/app.js` are monolithic, mixing DOM manipulation, state management, and business logic. This makes the code harder to test, maintain, and understand.
    *   **Fix Suggestion:** Consider breaking down these large files into smaller, more focused modules. For instance, separate the data fetching/preparation logic from the DOM rendering logic. Introducing a lightweight component pattern or a simple state manager could improve maintainability.

*   **[LOW] Hardcoded File Paths in Tests (tests/test_pipeline.py)**
    *   **Location:** `tests/test_pipeline.py` (e.g., lines 165-167)
    *   **Impact:** Hardcoding temporary paths like `/tmp/elsewhere` can cause test failures on systems where this directory doesn't exist or permissions are restricted (Bandit rule B108).
    *   **Fix Suggestion:** Use Python's `tempfile` module (e.g., `tempfile.TemporaryDirectory()`) to create platform-independent temporary directories for testing.

## 2. Security Issues

### Findings

*   **[HIGH] Widespread Use of `innerHTML` (frontend/js/)**
    *   **Location:** Extensive use in `frontend/js/scenes/echo_universe.js`, `frontend/js/scenes/scene_waves.js`, `frontend/js/gallery.js`, `frontend/js/app.js`, `frontend/js/core.js`.
    *   **Impact:** While an `escapeHtml` function is provided and used in many places, relying entirely on manual escaping when constructing HTML strings via `innerHTML` is highly error-prone and a common source of DOM-based Cross-Site Scripting (XSS) vulnerabilities. If any data field (e.g., from `derived_movies.csv` or an external API) is injected without escaping, it could lead to script execution.
    *   **Fix Suggestion:** Migrate away from `innerHTML` for dynamic content rendering. Use `textContent` where only text is needed. For complex DOM structures, use `document.createElement()` and `appendChild()`, or consider a lightweight templating library/framework that handles contextual escaping automatically (e.g., DOMPurify if `innerHTML` is absolutely necessary, or lit-html).

*   **[MEDIUM] `urllib.request.urlopen` with Unvalidated URLs (scripts/)**
    *   **Location:** `scripts/fetch_douban_languages.py` (line 81), `scripts/fetch_wikidata_languages.py` (line 121), `scripts/llm_judge_tier2b.py` (line 102).
    *   **Impact:** Bandit flags this (B310) because `urlopen` supports schemes like `file://`. If the URL passed to these functions can be influenced by untrusted input, it could lead to local file disclosure (LFD) or server-side request forgery (SSRF).
    *   **Fix Suggestion:** Explicitly validate that the URLs start with `https://` or `http://` before calling `urlopen`. Alternatively, switch to the `requests` library, which provides a more secure and ergonomic API for HTTP requests.

*   **[LOW] `subprocess.run` without `shell=False` Explicitly Stated or Validated Input (scripts/)**
    *   **Location:** `scripts/replay_v44_baseline.py` (line 162), `tests/test_pipeline.py` (lines 531, 1207).
    *   **Impact:** While `shell=True` is not used (which is good), Bandit still flags these calls (B603, B607) to remind developers to carefully validate the arguments passed to `subprocess.run`, especially if they come from external sources. In `test_pipeline.py`, a partial path `["node", ...]` is used.
    *   **Fix Suggestion:** Ensure all arguments to `subprocess.run` are safe and not derived from untrusted user input. For partial paths, consider using absolute paths resolved via `shutil.which('node')` to avoid PATH injection issues.

## 3. Reliability / Error Handling / Edge Cases

### Findings

*   **[MEDIUM] Unmanaged `setTimeout` Calls (frontend/js/)**
    *   **Location:** `frontend/js/app.js`, `frontend/js/scenes/scene_waves.js`, `frontend/js/echo/earth-map.js`.
    *   **Impact:** The code uses numerous `setTimeout` calls for animations and state transitions. If a user navigates away from a scene or triggers another event before the timeout fires, it can lead to race conditions, memory leaks, or attempts to modify DOM elements that no longer exist.
    *   **Fix Suggestion:** Implement a robust cleanup mechanism. Store timeout IDs and clear them (`clearTimeout`) when a component is destroyed, a scene is exited, or a new action supersedes the pending one. Consider using `AbortController` for managing complex async operations.

*   **[LOW] Use of `assert` in Production Scripts (scripts/)**
    *   **Location:** `scripts/replay_v44_baseline.py` (multiple lines), `scripts/fetch_douban_languages.py`.
    *   **Impact:** Bandit flags this (B101) because `assert` statements are removed when Python code is compiled to optimized byte code (running with `-O`). If these scripts are intended to be run in production or automated pipelines where `-O` might be used, the assertions (and their associated checks) will be silently bypassed.
    *   **Fix Suggestion:** Replace `assert condition, message` with explicit `if not condition: raise ValueError(message)` (or a more appropriate exception type) if the check is critical for data integrity or script execution.

## 4. Test Coverage Gaps and High-Risk Untested Paths

**Overall impression:** The Python data pipeline has commendable test coverage, verified via `tests/test_pipeline.py`. The presence of a CI workflow (`.github/workflows/validate.yml`) that runs these tests is excellent.

### Findings

*   **[MEDIUM] Limited Frontend Testing**
    *   **Impact:** While `tests/test_scrolly_select.mjs` exists, the vast majority of the complex frontend logic (ECharts integration, scene transitions in Three.js/Echo Universe, interactive components) lacks automated testing. This makes refactoring risky and increases the likelihood of regressions in the UI.
    *   **Fix Suggestion:** Introduce a frontend testing framework (e.g., Jest or Vitest for unit testing JS logic, Playwright or Cypress for end-to-end testing). Prioritize testing the core state transitions, data fetching, and the critical interactive elements.

## 5. Performance or Maintainability Concerns

### Findings

*   **[LOW] Large Inline SVG Data / Bloat**
    *   **Location:** The `grep` output showed massive inline strings, likely SVG or ECharts configurations, within the bundled JS or potentially in source files.
    *   **Impact:** Large inline strings can increase parse time and memory usage in the browser.
    *   **Fix Suggestion:** Ensure that large static assets (like complex SVGs or geoJSON data) are loaded asynchronously via `fetch` rather than being inlined into the JavaScript bundle, unless the budget strictly requires it and it's heavily gzipped. The project seems to have a budget check (`npm run check:budget`), which is good, but keep an eye on parse times.

## 6. Documentation and Developer-Experience Gaps

### Findings

*   **[LOW] Lack of JSDoc/Type Annotations in Complex Frontend Code**
    *   **Impact:** The JavaScript code lacks formal documentation or type annotations. Given the complexity of the data structures being passed around (e.g., the `film` objects, state objects), it can be difficult for a new contributor to understand the expected shape of the data.
    *   **Fix Suggestion:** Add JSDoc comments to key functions, especially those handling data transformations or complex state changes. Consider adopting JSDoc-based TypeScript checking (using `// @ts-check` at the top of files) to catch type-related errors during development without needing a full build step.
