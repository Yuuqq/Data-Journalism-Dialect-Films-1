# Code Review Report: Data-Journalism-Dialect-Films

## 1. Architecture and Code Organization Quality

**Overall impression:** The project is well-organized for a standalone data journalism piece. The separation of data processing scripts (`scripts/`), pre-calculated data assets (`data/`), and frontend visualization (`frontend/`) is clear and logical. The build process uses `esbuild` to bundle frontend assets, which is a good modern approach.

### Findings

*   **[MEDIUM] Component Coupling in Frontend (frontend/js/)**
    *   **Impact:** Files like `frontend/js/scenes/scene_waves.js` (>1700 lines) and `frontend/js/app.js` are monolithic, mixing DOM manipulation, state management, and business logic. This makes the code harder to test, maintain, and understand.
    *   **Fix Suggestion:** Consider breaking down these large files into smaller, more focused modules. For instance, separate the data fetching/preparation logic from the DOM rendering logic. Introducing a lightweight component pattern or a simple state manager could improve maintainability.

**[INFO] Hardcoded File Paths in Tests (tests/test_pipeline.py)**
    *   **Location:** `tests/test_pipeline.py` (e.g., lines 165-167)
    *   **Finding:** The test uses paths like `/tmp/elsewhere` to verify the logic of `manifest_source_display`. It only passes the `Path` object and does not write or create any directories, so there is no risk of failure on systems where the directory doesn't exist.
    *   **Action:** No fix is required.

## 2. Security Issues

### Findings

*   **[LOW] Widespread Use of `innerHTML` (frontend/js/)**
    *   **Location:** Extensive use in `frontend/js/scenes/echo_universe.js`, `frontend/js/scenes/scene_waves.js`, `frontend/js/gallery.js`, `frontend/js/app.js`, `frontend/js/core.js`.
    *   **Impact:** The project uses `innerHTML` to render dynamic content. While this can be a risk, the project uses a comprehensive `escapeHtml` function, and most fields are properly escaped. Additionally, the data is statically curated and not user-generated content (UGC), so the risk of XSS is minimal.
    *   **Fix Suggestion:** Ensure all dynamic data, such as `err.message` in `frontend/js/scenes/echo_universe.js` (line 600), is properly wrapped in `escapeHtml` before injection. Consider moving to `textContent` where HTML parsing is not needed.

*   **[INFO] `urllib.request.urlopen` with Unvalidated URLs (scripts/)**
    *   **Location:** `scripts/fetch_douban_languages.py` (line 81), `scripts/fetch_wikidata_languages.py` (line 121), `scripts/llm_judge_tier2b.py` (line 102).
    *   **Finding:** Bandit flags this (B310) because `urlopen` supports schemes like `file://`. However, the URLs in these scripts are constructed internally and always use HTTPS. They do not accept arbitrary URLs as input, so there is no Local File Disclosure (LFD) or Server-Side Request Forgery (SSRF) risk.
    *   **Action:** No fix is required.

*   **[LOW] `subprocess.run` without `shell=False` Explicitly Stated or Validated Input (scripts/)**
    *   **Location:** `scripts/replay_v44_baseline.py` (line 162), `tests/test_pipeline.py` (lines 531, 1207).
    *   **Impact:** While `shell=True` is not used (which is good), Bandit still flags these calls (B603, B607) to remind developers to carefully validate the arguments passed to `subprocess.run`, especially if they come from external sources. In `test_pipeline.py`, a partial path `["node", ...]` is used.
    *   **Fix Suggestion:** Ensure all arguments to `subprocess.run` are safe and not derived from untrusted user input. For partial paths, consider using absolute paths resolved via `shutil.which('node')` to avoid PATH injection issues.

## 3. Reliability / Error Handling / Edge Cases

### Findings

*   **[LOW] Unmanaged `setTimeout` Calls (frontend/js/)**
    *   **Location:** `frontend/js/app.js`, `frontend/js/scenes/scene_waves.js`, `frontend/js/echo/earth-map.js`.
    *   **Impact:** The code uses `setTimeout` calls for animations and state transitions. While unmanaged timeouts can cause issues, the core logic for flop overlay, scene selection, and universe handoff already implements robust cleanup mechanisms (`clearTimeout`) and token checks.
    *   **Fix Suggestion:** Ensure that any newly added timeouts follow the existing pattern of tracking timer IDs and clearing them appropriately when states change.

*   **[LOW] Use of `assert` in Production Scripts (scripts/)**
    *   **Location:** `scripts/replay_v44_baseline.py` (multiple lines).
    *   **Impact:** Bandit flags this (B101) because `assert` statements are removed when Python code is compiled to optimized byte code (running with `-O`).
    *   **Fix Suggestion:** Replace `assert condition, message` with explicit `if not condition: raise ValueError(message)` (or a more appropriate exception type) if the check is critical for data integrity or script execution.

## 4. Test Coverage Gaps and High-Risk Untested Paths

**Overall impression:** The Python data pipeline has commendable test coverage, verified via `tests/test_pipeline.py`. The presence of a CI workflow (`.github/workflows/validate.yml`) that runs these tests is excellent.

### Findings

*   **[MEDIUM] Limited Frontend Testing**
    *   **Impact:** While `tests/test_scrolly_select.mjs` exists, the vast majority of the complex frontend logic (ECharts integration, scene transitions in Echo Universe, interactive components) lacks automated testing. This makes refactoring risky and increases the likelihood of regressions in the UI.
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
