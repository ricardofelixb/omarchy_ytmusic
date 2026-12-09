# Fork inventory

| Change | Kind | Hooks and tests |
|---|---|---|
| Renew a Chromium sign-in while the same account is still signed in | Upstream candidate | `Worker.verify_session` in `backend/ytm.py` retries through `renew_from_browser` in `backend/ytm_auth.py`. Tests in `tests/backend/test_auth.py` and `tests/backend/test_worker.py`. |
| Wait to play a stream until YouTube makes it available | Upstream candidate | `backend/ytm_streams.py` passes `availableAt` through `streamEntry` in `YtmModel.js` to the timed load in `mpv/ytm-streams.lua`. Tests in `tests/backend/test_streams.py` and `tests/playback.test.js`. |
| Cycle panel tabs with Tab and Shift+Tab, including from Search | Preference | `Panel.qml` handles tab requests and `components/SearchView.qml` sends them even while the field has focus. Ctrl+N and Ctrl+P still cycle completions. `tests/menu.test.js` covers the shortcut and focus routing. |
| Open the selected row's menu with backslash | Preference | The menu shortcut in `YtmModel.js` feeds the existing handler in `Panel.qml`. Test in `tests/menu.test.js`. |

## Quick checks

- `uv lock --check --script backend/ytm.py`
- `node --check YtmModel.js`

For changed QML tests, run `QT_QPA_PLATFORM=offscreen qmltestrunner -input tests/qml` with Qt 6. `scripts/test.sh` runs the full suite. No known flaky tests.
