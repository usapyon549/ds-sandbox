# 017-causal-inference-with-DoWhy

DoWhyを用いて、因果推論の基本的なワークフローを試した実験。

IHDP（Infant Health and Development Program）データセットを使用し、因果モデルの構築、因果効果の識別・推定、Refutationによる推定結果の検証を実施。

## Dataset

- Dataset: IHDP（Infant Health and Development Program）
- Source: [CEVAE - GitHub](https://github.com/AMLab-Amsterdam/CEVAE)
- Target:
  - Treatment: `treatment`
  - Outcome: `y_factual`
- Features: `f1` ～ `f25`

今回使用したデータには、介入の有無を表す `treatment`、実際に観測された結果を表す `y_factual` のほか、反実仮想の結果を表す `y_cfactual` などが含まれる。

## Method

DoWhyを使用して、以下の手順で因果効果の推定と検証を行った。

### 1. Causal Model

`CausalModel` を使用して因果モデルを構築した。

今回は25個の特徴量を `common_causes` として指定している。

```python
model = CausalModel(
    data=df_data,
    treatment="treatment",
    outcome="y_factual",
    common_causes=list_features
)
```

### 2. Identify Effect

`identify_effect()` を使用して、因果効果を識別する。

今回は `maximal-adjustment` を指定し、利用可能な調整変数を用いた識別を試行した。。

識別結果では、Backdoor Adjustment による因果効果の推定式が得られた。一方、IVやFrontdoorについては、必要な変数が見つからず識別できなかった。

### 3. Estimate Effect

識別したEstimandに対して、`backdoor.propensity_score_weighting` を使用して因果効果を推定した。

傾向スコアの推定モデルには、`RandomForestClassifier` を指定している。

### 4. Refutation

推定結果の頑健性を確認するため、以下の3種類のRefutationを実施した。

- **Add a Random Common Cause**：ランダムな共通原因を追加し、推定結果への影響を確認。
- **Placebo Treatment**：実際のTreatmentをランダムなPlacebo Treatmentに置き換え、推定結果への影響を確認。
- **Use a Subset of Data**：データの一部を使用して再推定し、結果の変化を確認。

## Results

### Causal Effect Estimation

| 指標 | 結果 |
| --- | ---: |
| Causal Estimate | 4.0282 |
| ATE（単純な平均値の差） | 4.0211 |

DoWhyによる推定結果は約4.028となった。

比較用に、Treatmentの有無による `y_factual` の平均値の差も計算したところ、約4.021となった。

なお、こちらは観測されたグループ間の単純な平均値の差であり、交絡を調整した因果効果の推定値や真のATEと同じものではない。

### Refutation

| 検証手法 | Estimated Effect | New Effect | p-value |
| --- | ---: | ---: | ---: |
| Random Common Cause | 4.0282 | 4.0282 | 1.00 |
| Placebo Treatment | 4.0282 | -1.7353 | 0.00 |
| Subset of Data | 4.0282 | 4.0242 | 0.86 |

- **Random Common Cause**：ランダムな共通原因を追加しても推定値に変化はなかった。
- **Placebo Treatment**：Placebo Treatmentに置き換えると推定値が変化し、p-valueも0.00となった。
- **Subset of Data**：データの90%を使用した場合も、推定値は元の結果に近い値となった。

今回の結果では、Random Common CauseとSubset of Dataの検証では推定値が大きく変化しなかった。一方、Placebo Treatmentでは推定値が変化しており、検証方法によって異なる結果が得られた。

## Findings

今回の実験を通じて、DoWhyを使用した因果推論の基本的な流れを確認した。

- `CausalModel` による因果モデルの構築
- `identify_effect()` による因果効果の識別
- `estimate_effect()` による因果効果の推定
- `refute_estimate()` による推定結果の検証

また、因果効果を推定するだけでなく、Refutationを通じて推定結果の頑健性を確認することの重要性も理解した。

なお、今回の推定は、指定した特徴量によって交絡が十分に調整されているという仮定などに依存する。Refutationの結果だけで因果効果の妥当性が保証されるわけではないため、結果の解釈には注意が必要となる。

## Tech Stack

- Python
- DoWhy
- pandas
- NumPy
- scikit-learn
- Matplotlib