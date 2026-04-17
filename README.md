# NBA Web Demo

- 執行方式
  ```
  python app.py
  ```

- 選擇隊伍
  - 可透過輸入名稱或ID來快速尋找
- 選擇球員
  - 可透過輸入名稱或ID來快速尋找
- 預測
  - 顯示隊伍以及球員圖片
  - 點擊球員圖片可以進入該球員的資料頁面
- 範例
![sample1](static/images/samples/sample1.png "sample1")
![sample2](static/images/samples/sample2.png "sample2")

# NBA 比賽預測系統 

## 專案概述

這是一個基於深度學習的 NBA 比賽結果預測系統，使用者可以選擇兩支隊伍和各自的5名球員，系統會使用訓練好的 LSTM 模型預測比賽勝率，並以視覺化的方式呈現預測結果。

---

## 專案功能

### 1. **隊伍與球員選擇**
- 支援30支NBA球隊選擇
- 動態載入每支球隊的球員名單（透過 AJAX）
- 支援透過名稱或ID搜尋球員
- 每個隊伍必須選擇5名球員
- 防止重複選擇（同一球員不能同時在兩隊）

### 2. **比賽結果預測**
- 使用深度學習模型（LSTM）進行預測
- 輸出主場和客場隊伍的勝率
- 自動判斷獲勝隊伍

### 3. **結果展示**
- 顯示兩隊隊徽
- 顯示選中的球員頭像（從NBA官方CDN載入）
- 點擊球員圖片可連結到NBA官方統計頁面
- 視覺化呈現預測結果

### 4. **效能優化**
- Session快取機制：避免相同組合重複計算
- 支援正反向組合檢測（隊伍1 vs 隊伍2 = 隊伍2 vs 隊伍1）

---

## 技術棧

### 後端
- **Flask** - Web框架
- **SQLite** - 資料庫（儲存球隊和球員資訊）
- **TensorFlow/Keras** - 深度學習框架
- **Pandas/NumPy** - 資料處理
- **scikit-learn** - 資料預處理（MinMaxScaler）

### 前端
- **HTML5/CSS3** - 結構與樣式
- **Tailwind CSS** - 響應式UI框架
- **JavaScript/jQuery** - 互動邏輯
- **Select2** - 增強型下拉選單（支援搜尋）

### 機器學習
- **LSTM (Long Short-Term Memory)** - 序列預測模型
- **特徵工程** - 從球員數據中提取1444個特徵
- **資料標準化** - MinMaxScaler進行特徵縮放

---

## 系統架構

### 專案結構
```
NBA-Web-Demo-main2/
├── app.py                 # Flask主應用程式
├── modules/
│   └── mod.py            # 預測模型類別
├── templates/
│   ├── index.html        # 首頁（選擇隊伍和球員）
│   └── predict.html      # 預測結果頁面
├── static/
│   ├── css/             # 樣式表
│   ├── javascript/      # 前端邏輯
│   └── images/          # 靜態圖片（球隊標誌）
├── model/
│   └── final_model.h5   # 訓練好的LSTM模型
└── data/
    ├── NBA.db           # SQLite資料庫
    └── Looki.csv        # 球員數據集
```

### 資料流程
1. **使用者選擇** → 選擇兩支隊伍和10名球員
2. **資料查詢** → 從SQLite資料庫取得球員資訊
3. **特徵提取** → 從CSV檔案提取球員特徵數據
4. **資料預處理** → 標準化特徵向量
5. **模型預測** → LSTM模型輸出勝率
6. **結果展示** → 渲染預測結果頁面

---

### 1. **模組化設計**
- 將預測邏輯封裝在 `PredictionModel` 類別中
- 分離業務邏輯和路由處理
- 易於維護和測試

### 2. **Session快取機制**
```python
# 檢查是否已有相同組合的預測結果
for prediction in session['predictions']:
    if set(prediction['players1']) == set(selectedPlayers1):
        return cached_result  # 直接返回快取結果
```

### 3. **動態資料載入（AJAX）**
- 選擇隊伍後，動態載入該隊伍的球員名單
- 減少初始頁面載入時間
- 提升使用者體驗

### 4. **前端驗證**
- 確保每個隊伍選擇5名球員
- 防止重複選擇
- 即時反饋使用者錯誤

### 5. **特徵工程**
- 從1444個特徵中選取關鍵特徵
- 使用MinMaxScaler進行標準化
- 處理缺失值（未找到球員時填充0）