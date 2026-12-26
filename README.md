# ML_11.30
# 遞迴神經網路（RNN）練習與作業：CGM 血糖預測

## 3 句話摘要
1. **目標**：以模擬連續血糖監測（CGM）資料（14 天、每 5 分鐘一筆、共 4,032 筆、無缺值）為基礎，利用過去歷史血糖預測未來 30 分鐘（6 步）與 60 分鐘（12 步）的血糖值。
2. **方法**：採時間順序切分訓練／驗證／測試集並以訓練集標準化，比較 Naive Persistence、SimpleRNN、LSTM 與 GRU（32 units），並延伸評估回看長度（12、24、36 步）與預測距離。
3. **檢核**：基本題 1、3、4、5 皆通過自我檢查；GRU 以測試 RMSE `11.40 mg/dL`（MAE `7.72`、參數 `3,393`）優於 SimpleRNN（`12.02`）、LSTM（`12.42`）與 Naive（`13.98`）。

## 實驗結果總覽（Horizon = 6 步 / 30 分鐘）

| 模型 | Test RMSE (mg/dL) | Test MAE (mg/dL) | Params |
| :--- | :---: | :---: | :---: |
| Naive (persistence) | 13.98 | 9.99 | 0 |
| SimpleRNN | 12.02 | 8.21 | 1,121 |
| LSTM | 12.42 | 8.23 | 4,385 |
| GRU | 11.40 | 7.72 | 3,393 |

## 檔案說明
- `notebooks/ML_W12_RNN_練習與作業_v1.5.ipynb`：Colab 練習與作業檔
- `docs/ML_W12_RNN_練習與作業_v1.5.ipynb - Colab_2.pdf`：執行結果匯出 PDF 備份
- `REPORT.md`：延伸實驗與重點觀察紀錄
