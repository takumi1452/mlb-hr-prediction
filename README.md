# MLB HR Prediction

MLBの選手の次シーズンHR数を予測するデータ分析プロジェクト。

## Step 0
2023年のHRを用いて、2024年のHRを予測する線形回帰モデルを作成。

### 特徴量
- HR（前年）

### モデル
- 線形回帰

### 評価指標
- MAE
- RMSE

### 結果
- MAE: 5.56
- RMSE: 7.01

## 使用技術
- Python
- Jupyter Notebook
- pandas
- scikit-learn
- pybaseball

## Step 0.5
2023年のHRに加えて、PAを特徴量として追加し2024年のHRを予測する線形回帰モデルを作成。

### 特徴量
- HR
- PA

### モデル
- 線形回帰

### 結果
- MAE: 5.56
- RMSE: 7.01
→ Step0よりわずかに精度改善