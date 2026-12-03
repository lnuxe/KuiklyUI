# KuiklyUI #1933 — Android 列表底部松手回弹终点取证

设备：Android 模拟器 `emulator-5554`（1080x2340 @ 480dpi）
复现工程：`KuiklyUI-RefreshBounceDemo`（issue 作者提供），仅把 `REFRESH_HOLD_MILLIS` 8s→60s 以方便 adb 手势在窗口内走到底部，未改动被测行为。
被测 SDK：`com.tencent.kuikly-open:core-render-android:2.30.0-1.9.22`

## 页面读数对照（同设备、同工程、同手势，仅 SDK 不同）

| 场景 | 版本 | state | offset | max | max-offset |
|------|------|-------|--------|-----|------------|
| 刷新期间滑到底部并松手 | 正式版 2.30.0-1.9.22 | REFRESHING | 138.00 | 194.00 | **56.00** |
| 刷新期间滑到底部并松手 | 补丁版 | REFRESHING | 194.00 | 194.00 | **0.00** |
| 刷新结束(IDLE)后到底部松手 | 正式版 | IDLE | 194.00 | 194.00 | 0.00 |
| 刷新结束(IDLE)后到底部松手 | 补丁版 | IDLE | 194.00 | 194.00 | 0.00 |
| 顶部下拉触发刷新 | 正式版 | REFRESHING | -56.00 | 194.00 | 250.00 |
| 顶部下拉触发刷新 | 补丁版 | REFRESHING | -56.00 | 194.00 | 250.00 |
| 顶部短距下拉松手（未触发刷新） | 正式版 | IDLE | 0.00 | 194.00 | 194.00 |
| 顶部短距下拉松手（未触发刷新） | 补丁版 | IDLE | 0.00 | 194.00 | 194.00 |

`max-offset = 56.00` 即刷新头高度（56pt），表现为到底后仍差一个刷新头的高度、底部露白。

## 文件

- `before-2-bottom.png` / `before-3-release.png` / `before-4-settled.png`：正式版，`max-offset = 56.00`
- `after-2-bottom.png` / `after-3-release.png` / `after-4-settled.png`：补丁版，`max-offset = 0.00`
- `before-top-refresh.png` / `after-top-refresh.png`：顶部下拉触发刷新，两者同为 `offset = -56.00`（回归对照）
- `before-top-release.png` / `after-top-release.png`：顶部短距下拉松手，两者同为 `offset = 0.00`（回归对照）