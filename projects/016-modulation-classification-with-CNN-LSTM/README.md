# 016-modulation-classification-with-CNN-LSTM

RadioMLデータセットを用いた、CNN-LSTMによる変調方式の分類と、SNRごとの分類性能の比較。

## Overview

無線信号のIQデータを入力として、CNN-LSTMによる変調方式の分類を行った。

CNNで信号から特徴を抽出・圧縮し、LSTMで時系列方向の特徴を学習するモデルを構築した。

SNR（Signal-to-Noise Ratio）を -20、0、20 の3条件に分けて学習・評価し、SNRによる分類性能の違いを確認した。

## Dataset

[kaggleのRadioMLデータセット](https://www.kaggle.com/datasets/pinxau1000/radioml2018)を使用。

- 入力：IQデータ（1024ステップ、I/Qの2チャンネル）
- 目的変数：変調方式
- クラス数：24クラス
- SNR：-20、0、20

変調方式は、OOK、ASK、PSK、QAM、AM、FM、GMSKなどの24種類。

データセットに含まれるクラス情報をもとに、各クラスを数値IDに変換して使用した。

## Method

### 1. Data Preparation

HDF5形式のデータを `h5py` で読み込み、指定したSNRのデータを抽出した。

目的変数はOne-hot形式からクラスIDに変換した。

データは以下の割合で分割した。

| Dataset | Ratio |
| :--- | ---: |
| Train | 60% |
| Validation | 20% |
| Test | 20% |

乱数シードを設定し、クラス比率を維持する層化分割を行った。

### 2. CNN-LSTM Model

CNNとLSTMを組み合わせた分類モデルを構築した。

**CNN**

- Conv1D
- Batch Normalization
- ReLU
- Max Pooling

2段の畳み込み層で特徴を抽出し、Max Poolingによって時系列方向の長さを1024から64に圧縮した。

**LSTM**

CNNで抽出した特徴をLSTMに入力し、時系列方向の特徴を学習した。

最後の出力を全結合層に渡し、24クラスの分類を行う。

### 3. Training

- Loss Function：Cross Entropy Loss
- Optimizer：Adam
- Learning Rate：0.001
- Epochs：100
- Batch Size：256

ValidationデータでLossとAccuracyを確認しながら学習を行った。

### 4. Evaluation

Testデータを用いて分類性能を評価した。

評価指標にはAccuracy、Precision、Recall、F1-scoreを使用した。

また、クラスごとのPrecision、Recall、F1-scoreを棒グラフで可視化し、変調方式ごとの分類性能を確認した。

## Results

### 1. Overall Performance

各SNRにおける分類結果を比較する。

| SNR | Accuracy | Macro F1 |
| :---: | ---: | ---: |
| -20 | 0.0429 | 0.0427 |
| 0 | 0.4774 | 0.4773 |
| 20 | 0.7751 | 0.7744 |
| All | 0.4343 | 0.4384 |

※ Allは3種類のSNRを混ぜたデータセットで、学習、評価した結果。

SNRが高くなるにつれて分類性能が向上する結果となった。

特にSNR -20 dB ではAccuracyが約0.043となり、24クラス分類としてはランダム分類に近い性能だった。一方、SNR 20 dB ではAccuracyが約0.775となり、一定の分類性能が得られた。

### 2. Classification Report by SNR

各クラスのPrecision、Recall、F1-scoreを可視化した。

#### SNR -20 dB

![SNR -20 dB Classification Report](./figs/-20_classification_report_graph.png)

ほとんどのクラスでF1-scoreが低く、変調方式を十分に分類できていない結果となった。

#### SNR 0 dB

![SNR 0 dB Classification Report](./figs/0_classification_report_graph.png)

クラスによって分類性能に差が見られた。

一部のクラスでは高いF1-scoreが得られた一方、低い性能にとどまるクラスもあった。

#### SNR 20 dB

![SNR 20 dB Classification Report](./figs/20_classification_report_graph.png)

全体的に分類性能が向上した。

特に、いくつかのクラスではF1-scoreが0.9以上となった。一方で、クラスによっては依然として分類が難しい結果となった。

#### All SNR

![All SNR Classification Report](./figs/all_classification_report_graph.png)

3種類のSNRを合わせた結果では、Macro F1は約0.438となった。

SNRごとの分類性能に差があるため、全体の評価結果にもその影響が表れている。

## Findings

今回の実験では、CNN-LSTMを用いた変調方式の分類を行い、SNRによって分類性能が大きく変化することを確認した。

SNR -20 dB では分類性能が非常に低く、SNR 0 dB では一部のクラスで分類できるようになり、SNR 20 dB では全体的に性能が向上した。

この結果から、今回のモデルでは信号とノイズの比率（SNR）が分類性能に大きく関係していることが分かった。

また、同じSNR条件でもクラスによって分類性能に差があり、変調方式ごとに分類の難しさが異なることも確認できた。

なお、SNRごとに評価はしているが、変調方式の分類性能と、実際の無線通信における通信品質は同じものではない。今回の実験では、通信品質そのものの評価は対象外としている。

## Other Idea

今回はI/Qチャネルの時系列データをそのまま入力として使用したが、以下のような改善案も考えられる。

- 振幅と位相の特徴量を追加する
- バンドパスフィルタなどで対象周波数帯域を抽出する
- モデル構造やハイパーパラメータを調整する

## Conclusion

RadioMLデータセットを用いて、CNNとLSTMを組み合わせた変調方式分類を試した。

SNRによって分類性能が大きく変化することを確認できた。

今回は基本的なCNN-LSTMモデルによる動作検証を中心としたため、モデル構造やハイパーパラメータの最適化、誤分類の詳細な分析などは今後の検証課題とする。

## Tech Stacks

- Python
- NumPy
- pandas
- h5py
- PyTorch
- scikit-learn
- Matplotlib