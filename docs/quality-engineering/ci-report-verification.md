# CI report verification, 17 December 2026

The Playwright and Allure reports from the 12 December push to `main` both opened in headless Chromium. They showed the same six passing tests. The generated Allure files reached `gh-pages`, but the public report URL returned HTTP 404 on 17 December. [Verification request #7](https://github.com/marmiou/playwright-repo/issues/7) · [Pages access follow-up #43](https://github.com/marmiou/playwright-repo/issues/43)

## Successful run

[Application CI run 48991546685](https://github.com/marmiou/playwright-repo/actions/runs/48991546685) tested [main revision 5c661e3](https://github.com/marmiou/playwright-repo/commit/5c661e3fcea4e8a9f457a85e5ca459fbbbab618e). The following checks used the artifacts downloaded from that run. The HTML reports were served over loopback in an offline Linux environment.

| Output | Observed result |
| --- | --- |
| [Playwright HTML](https://github.com/marmiou/playwright-repo/actions/runs/48991546685/artifacts/16623303848) | The report listed `has title` and `get started link` for Chromium, Firefox and WebKit. The Chromium `has title` case opened with the navigation and title assertion in its steps. |
| [Playwright JSON](https://github.com/marmiou/playwright-repo/actions/runs/48991546685/artifacts/16623293813) | Six expected results, zero skipped, unexpected or flaky results. |
| [Allure HTML](https://github.com/marmiou/playwright-repo/actions/runs/48991546685/artifacts/16623153626) | The overview showed six cases across three browser projects. Opening the WebKit `has title` case showed a passed status, the correct project and its navigation and assertion steps. All six generated case records reported `passed`. |

The [Playwright job](https://github.com/marmiou/playwright-repo/actions/runs/48991546685/job/150687113125) generated Allure from nonempty `allure-results/`. CI retains the generated report rather than a separate archive of the raw adapter output. Neither the Playwright JSON nor the six Allure case records listed attachments on this passing run. The project config retains screenshots and traces on failure. The HTML artifacts expire on 19 December and the Playwright JSON expires on 26 December 2026.

## Public report

The [deploy job](https://github.com/marmiou/playwright-repo/actions/runs/48991546685/job/150687610531) completed successfully. All 40 files in the downloaded Allure report matched the files in [gh-pages revision db55792](https://github.com/marmiou/playwright-repo/tree/db55792ed27e7bc71498bf7db3fef56c08729af0) byte for byte. The branch added only `.nojekyll`. An HTTP GET to the [project Pages URL](https://marmiou.github.io/playwright-repo/) returned GitHub Pages' 404 page, and the repository API reported `has_pages: false`. Public access and freshness after the next main run remain open in [#43](https://github.com/marmiou/playwright-repo/issues/43).

## Failed runs

In [run 48991300177](https://github.com/marmiou/playwright-repo/actions/runs/48991300177), lint failed before Playwright ran. The browser and deploy jobs were skipped and the run produced no artifacts. Across the 11 failed application workflows available on 17 December, none had a failed Playwright test step or a retrievable artifact. For example, the older [combined job](https://github.com/marmiou/playwright-repo/actions/runs/41299401367/job/124827023878) failed during Node setup. Upload and download of failure attachments from an actual failing browser test in Actions remain unverified.

A separate offline Chromium run used the repository's screenshot and trace settings, Playwright 1.65.2 and allure-playwright 3.16.0. A deliberately failing assertion on a local page exited with code 1. Playwright recorded one unexpected result with screenshot, trace and error context files. The raw Allure result marked the case failed and referenced a PNG and a Playwright trace. This checks what the reporters produce before any Actions upload.
