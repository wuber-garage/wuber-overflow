# wuber-overflow

Extra runners for the checks of [WuberAddon/wuber](https://github.com/WuberAddon/wuber).

When WuberAddon/wuber's own runners are all busy, its checks run asks for its heavy checks (the test suite, the layout
check and the language pass) to run here instead. The one workflow here, `.github/workflows/overflow.yml`, holds no test
steps of its own: it calls WuberAddon/wuber's `checks-heavy.yml`, the same file its own runs use, on the exact commit asked
for. WuberAddon/wuber's run then checks that the run here used that very file and this workflow unchanged, before it
counts the result. The source of this workflow is `tools/ci-overflow/overflow.yml` in WuberAddon/wuber; edit it there.

No secrets are used here. Runs start only by workflow_dispatch.
