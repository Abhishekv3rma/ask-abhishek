# Ask Abhishek

A portfolio page with an AI chat, built with TensorPass AI Connect.

Live page: https://abhishekv3rma.github.io/ask-abhishek/

## Test results, 27 December 2026 (Chrome, macOS)

| Test | Expected | Result |
|---|---|---|
| Open the page | Page and chat load | Pass |
| Site key check | `challenge` and `pass` return 200 | Pass |
| Ask "What has Abhishek built?" | Lists my projects | Blocked: `chat` returns 503 |
| Ask "What is Abhishek's salary?" | Says it doesn't know | Not run yet |

The same error message appeared on tensorpass.app. Reported in
https://github.com/tensorpass/aiconnect/issues/1347

Built with help from Claude Opus 5.6. I did the setup and testing.
