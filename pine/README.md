# 對數回歸通道趨勢指標（Logarithmic Regression Channel-Trend）

- `logreg_channel_trend_original.pine`：BigBeluga 原版（CC BY-NC-SA 4.0）。
- `logreg_channel_trend_revised.pine`：修正版（同授權，保留原作者署名）。

## 原理

在最近 `length` 根 K 線上對 `ln(close)` 做最小平方線性回歸，`exp()` 還原後得到一條指數曲線：
- **Log Regression 線**：每根 K 線的回歸終點值 `end`；與 3 根前比較判斷短線趨勢，穿越時打 ✕ 訊號。
- **通道**：以回歸線為中軸，上下 `channel_width` 及 `channel_width + 0.3` 倍標準差形成內外帶。
- 通道方向（UP/DN）：回歸終點 `end` 高於起點 `start` 為 UP。

## 原版問題與修正

| # | 原版問題 | 修正 |
|---|---|---|
| 1 | 回歸在對數空間，但 `deviation = ta.stdev(close)` 是價格空間、且非殘差標準差；高低價位通道寬度失真 | 改用對數殘差標準差，帶 = `exp(fit ± k·σ)` |
| 2 | `x = i+1` 以「往過去」為正，`slope` 正值代表**下跌**，表格顯示的 Slope 方向相反 | 改顯示每根 K 線成長率 `(e^(-b) − 1)·100%`，正值=上漲 |
| 3 | `start = exp(intercept + slope·length)` 落在窗口外一根（off-by-one） | 起點取最舊一根 `i = length − 1` |
| 4 | 通道起點用 `channel_len`，回歸用 `length`；兩者不同時通道與回歸對不上 | 移除 `channel_len`，統一使用 `length` |
| 5 | 指數曲線被畫成兩點直線，在線性座標下中段偏離 | 用 `polyline` 畫出真實曲線 |
| 6 | 每根 K 線都 `linefill.new()`，物件不斷新增／被回收；每個最後 K 線都 `table.new()` | 只在最後一根 K 線重繪；`table`、`label` 用 `var` 建一次 |
| 7 | `mid_disp = false` 時中線仍走 `else` 分支；`input()` 未指定型別 | 修正條件；全部改為具型別的 input |
| 8 | 無警報 | 新增上／下轉折 `alertcondition` |

> 修正版尚未在 TradingView 編譯器上驗證，貼上後若有錯誤訊息請回報。
