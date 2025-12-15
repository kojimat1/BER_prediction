# BER 発生予測（ノートブック群） — 2025-02-26版

最終更新: 2025-02-26

このリポジトリには、BER（=本ノートブック内では「開花数 / 着果率 / 病気率」を扱う実験）に関連する機械学習モデルを実装した Jupyter Notebook（.ipynb）が格納されています。各ノートブックは Google Colab 上での実行を想定して作成されています。

重要: ノートブックは実データファイル `250226_Parameter_list.tsv` を読み込みます。実行前にデータを Colab にアップロードするか Google Drive に置いてマウントしてください。

---

## 含まれるファイル
- 250226_ML_NN.ipynb — アルゴリズム: ニューラルネットワーク（scikit-learn の MLPRegressor を使用）
- 250226_ML_RF.ipynb — アルゴリズム: ランダムフォレスト（RandomForestRegressor）
- 250226_ML_SVM.ipynb — アルゴリズム: サポートベクトル回帰（SVR）
- 250226_Parameter_list.tsv — 入力データ（ノートブック実行に必要）
- README_ja.md — この日本語版ドキュメント
- README_en.md — 英語版ドキュメント（別ファイル）

ノートブック実行で作成される出力（例）:
- 250226_optimization_results_with_GridCV_NN.txt
- 250226_optimization_results_with_GridCV_RF.txt
- 250226_optimization_results_with_GridCV_SVM.txt

---

## 目的（概要）
各ノートブックは以下を実施します（目的変数はノートブック中の列名で扱っています）:
- データ読み込み（`250226_Parameter_list.tsv`）
- 前処理（カテゴリ変数の One-Hot エンコーディング、数値変数の MinMax スケーリング）
- モデル学習（3手法: NN / RF / SVM）
- ハイパーパラメータ探索（GridSearchCV を用いた 5 分割 CV）
- 入力パラメータ探索（scikit-optimize の gp_minimize を用いたベイズ最適化で「目的（予測値）を最大化」する入力条件探索）
- モデル評価（5 分割 CV の R², MAE、全データでの R²/MAE、Permutation Importance）
- 結果のテキスト出力（上記 txt ファイル）

---

## ノートブックごとの実装メモ（実ファイルを参照）
共通の前処理:
- カテゴリ: `brand` を OneHotEncoder（期待カテゴリ: "Amatoubijin", "Kyomidori"）
- 数値: `Calcium_concentration`, `Potassium_concentration`, `week`, `cumulative_temperature`, `cumulative_light` を MinMaxScaler で 0–1 に変換
- 目的変数: `flowering`（開花数）, `fruiting_rate`（着果率）, `disease_rate`（病気率）

MLP（250226_ML_NN.ipynb）
- モデル: sklearn.neural_network.MLPRegressor
- GridSearchCV の探索例: hidden_layer_sizes=(32,),(64,),(128,),(64,32),(32,32)、alpha=[1e-4,1e-3,1e-2]、learning_rate_init=[1e-3,1e-4]
- max_iter=500（ノートブック実行中に収束警告が出る場合があります。必要なら max_iter を増やすか solver/学習率を調整してください）
- ベイズ最適化: skopt.gp_minimize を用いて与え得る入力パラメータ（week, cumulative_temperature, cumulative_light, Ca, K, brand）で予測値が最大となる組合せを探索

Random Forest（250226_ML_RF.ipynb）
- モデル: sklearn.ensemble.RandomForestRegressor
- GridSearchCV の探索例: n_estimators=[50,100,200], max_depth=[None,5,10,20], min_samples_split=[2,5,10]
- 同じくベイズ最適化で入力条件の探索を実施

SVM（250226_ML_SVM.ipynb）
- モデル: sklearn.svm.SVR（RBF カーネル）
- GridSearchCV の探索例: C, gamma, epsilon の候補を指定
- ベイズ最適化を同様に実施

Permutation Importance
- 各モデルに対して permutation_importance を実行し、重要度を算出。ノートブックでは importances_mean を合計して 100% に正規化する表示を行っています。

---

## 実行環境（想定）
- 実行場所: Google Colab（各ノートブック内に pip install セルあり）
- 必要な主要パッケージ（ノートブック先頭でも pip install しているもの）
  - numpy, pandas
  - scikit-learn
  - scikit-optimize (skopt)
  - matplotlib / seaborn（可視化用）
- 各ノートブックは Colab に合わせたセル順で実行してください（上から順に実行するだけで依存ライブラリのインストール → データ読み込み → 前処理 → 学習 → 評価が進みます）

注:
- MLPRegressor は scikit-learn の CPU 実装であり、GPU は必須ではありません（本稿のノートブックでは TensorFlow/Keras を用いた GPU 実行はしていません）。ただし、より大規模な NN を使う場合は TensorFlow/Keras を検討してください。

---

## 実行手順（Google Colab 推奨）
1. Colab の「ファイル > ノートブックを開く > GitHub」からリポジトリ URL またはノートブック名で開く、または GitHub のノートブックページから「Open in Colab」ボタンを使う。  
2. ノートブック冒頭の pip インストールセルを実行（例: scikit-optimize のインストールが含まれます）。  
3. データファイル `250226_Parameter_list.tsv` を Colab にアップロードするか、Google Drive に配置してマウントしてください。ノートブック中の読み込みパスを必要に応じて修正します。  
4. 各セルを上から順に実行します。計算負荷の高い部分（GridSearchCV や gp_minimize）は時間がかかるので注意してください。

---

## 主要な出力（ノートブック実行例）
ノートブック実行時に出力される例（本ノートブック群の実行例から抜粋）:
- NN（250226_ML_NN.ipynb） -> 全データ評価: R² (flowering=0.7956, fruiting_rate=0.7116, disease_rate=0.5998)
- RF（250226_ML_RF.ipynb） -> 全データ評価: R² (flowering=0.8742, fruiting_rate=0.7657, disease_rate=0.6300)
- SVM（250226_ML_SVM.ipynb） -> 全データ評価: R² (flowering=0.8071, fruiting_rate=0.7730, disease_rate=0.5359)

（上記はノートブック内での一回の実行結果の例であり、データや乱数シード、前処理の変更によって変わります。）

---

## 再現性・注意点
- 前処理（欠損値処理、列選択、スケーリング等）により結果は大きく変わります。ノートブック内の前処理セルを理解してから実行してください。  
- MLPRegressor は max_iter による収束失敗の警告が出ることがあります（ノートブック実行ログ参照）。その場合は max_iter を増やす、学習率を変更する、あるいは別の最適化手法を試してください。  
- SVM はデータ数や特徴量が多いほど計算コストが上がります。必要に応じて特徴選択や PCA を検討してください。  
- ベイズ最適化（gp_minimize）は探索回数（n_calls）により結果の安定度が変わります。実行時間と相談して設定してください。

---

## ライセンス / 問い合わせ
- 現時点ではライセンスファイルは含まれていません。必要なら LICENSE（例: MIT）を追加してください。  
- 問い合わせ／バグ報告はリポジトリの Issues へお願いします。作成者: kojimat1
