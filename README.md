# **建立兩版本**
```
.cache/
│
├── hawkeye_xgb_model_V1.pkl
├── hawkeye_xgb_model_V2_TimeBucket.pkl
│
├── 特徵工程完成後中繼資料_V1.pkl
├── 特徵工程完成後中繼資料_V2_TimeBucket.pkl
│
├── hawkeye_feature_importance_V1.csv
└── hawkeye_feature_importance_V2_TimeBucket.csv
```

# **新增特徵欄位所放位置**
```
│
├── 開始特徵工程.py
│
└── packages/
    └── bok-hawkeye-lib/
        └── src/
            └── bok_hawkeye_lib/
                └── core/
                    └── feature_engineering/
                        ├── feature_engineering.py
                        ├── Time_bucket.py       ← 新增
                        ├── Flow.py
                        ├── Session.py
                        └── ...
```
# **流程順序**
```
原始交易資料 CSV
        ↓
開始資料前處理.py
        ↓
開始特徵工程.py
        ↓
產生 Time_bucket
        ↓
特徵工程完成後中繼資料.pkl
        ↓
train_fraud_model_validation.py
        ↓
模型訓練與評估
```


# **整體專案架構**


```
workspace/
│
├── .cache/
│   ├── hawkeye-raw-data-25072601/
│   │   └── 原始 CSV
│   │
│   ├── V1/
│   │   ├── model.pkl
│   │   └── feature_data.pkl
│   │
│   └── V2_TimeBucket/
│       ├── model.pkl
│       ├── feature_data.pkl
│       └── feature_importance.csv
│
├── code/
│   ├── 開始資料前處理.py
│   ├── 開始特徵工程.py
│   ├── train_fraud_model_validation.py
│   ├── train_fraud_model_production.py
│   ├── score_hawkeye_model.py
│   └── score_hawkeye_model_def_ver.py
│
├── packages/
├── .venv/
├── README.md
└── pyproject.toml

```
