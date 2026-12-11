# ds-sandbox

機械学習・データサイエンスを中心とした技術検証用リポジトリです。

[portfolio](https://github.com/usapyon549/portfolio) や [ml-lab](https://github.com/usapyon549/ml-lab) のような一定の完成度でまとめたプロジェクトとは異なり、興味を持ったテーマや技術を気軽に試しながら学習記録として残すことを目的としています。

Notebook ベースの小規模な分析や実験が中心で、データ分析、機械学習、LLMなど幅広いテーマを扱います。

ローカル環境に加え、Amazon SageMaker Studio Lab、 Google Colab、 Kaggle Notebookなどのクラウド環境でも検証を行っています。

---

## Projects

### **001-mushroom-classification**
毒キノコデータセットを用いた分類モデル比較  
[リンク](projects/001-mushroom-classification/README.md)

### **002-wine-quality-modelling**
ワインの化学成分データセットを用いた回帰・分類モデルの比較  
[リンク](projects/002-wine-quarity/README.md)

### **003-fakenews-classification**
日本語フェイクニュースデータセットを用いた分類モデルの比較  
[リンク](projects/003-fakenews-classification/README.md)

### **004-ecommerce-analysis**
ecサイトの購買データセットを用いたRFM/MBA分析  
[リンク](projects/004-ecommerce-analysis/README.md)

### **005-nasa-randomized-battery-usage**
リチウムイオン電池の充放電データセットを用いた時系列予測モデルの構築  
[リンク](projects/005-nasa-randomized-battery-usage/README.md)

### **006-census-income**
Adult Census Income データセットを用いて予測モデル作成の際の欠損値補完の検証  
[リンク](projects/006-census-income/README.md)

### **007-telco-customer-churn**
通信サービス契約者データを用いた顧客解約予測(チャーン予測)とSHAPによるモデル解釈  
[リンク](projects/007-telco-customer-churn/README.md)

### **008-beijing-multi-site-air-quality**
北京市12観測地点の大気汚染データを用いた、NGBoostによる将来のPM2.5予測と予測の不確実性（確率分布）の推定  
[リンク](projects/008-beijing-multi-site-air-quality/README.md)

### **009-ecommerce-funnel-analysis**
大規模ECデータを用いた、Polarsによる簡易ファネル分析  
[リンク](projects/009-ecommerce-funnel-analysis/README.md)

### **010-portfolio-optimisation**  
yfinance で取得した複数銘柄の価格データを用いて、CVXPY による制約付きポートフォリオ最適化の試行  
[リンク](projects/010-portfolio-optimisation/README.md)

### **011-linear-programming**
線形計画問題（LP）と混合整数線形計画法（MILP）を用いた、工場の生産計画最適化  
[リンク](projects/011-linear-programming/README.md)

### **012-dry-bean-classification**
UCI Dry Bean Datasetを用いた、特徴量生成・特徴量選択・次元削減手法の比較実験  
[リンク](projects/012-dry-bean-classification/README.md)

### **013-movie-review-classification-with-LIME**
映画レビューのポジションネガティヴ分類と、LIMEによる単語の影響度の確認  
[リンク](projects/013-movie-review-classification-with-LIME/README.md)

### **014-amazon-computers-node-classification-with-GNN**
Amazon Computersデータセットを用いたノード分類と、LightGBM・GCN・GATの性能比較  
[リンク](projects/014-amazon-computers-node-classification-with-GNN/README.md)

### **015-walking-isochrone-analysis**
OSMnxとNetworkXを用いた徒歩の到達圏分析の試行   
[リンク](projects/015-isochrone-analysis/README.md)

### **016-modulation-classification-with-CNN-LSTM**
RadioMLデータセットを用いた、CNN-LSTMによる変調方式の分類と、SNRごとの分類性能の比較。   
[リンク](projects/016-modulation-classification-with-CNN-LSTM/README.md)

### **017-causal-inference-with-DoWhy**
DoWhyを用いて、因果推論の基本的なワークフローを試した実験。   
[リンク](projects/017-causal-inference-with-DoWhy/README.md)

