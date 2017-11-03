# 日本語・中国語単語分割のサーベイ

## 日本語単語分割 (JWS)
日本語における単語分割は，形態素解析として品詞付与と同時に行うことが多い．統計的手法に基づく代表的な形態素解析ツールには，MeCab (Kudo 2004)，kytea (Neubig 2011)，JUMAN (Kurohashi 1994)/JUMAN++ (Morita 2015) がある．

### 統計的手法：ラティスベース

#### (Kudo 2004) Applying Conditional Random Fields to Japanese Morphological Analysis, EMNLP, 2004
To be written

#### (Morita 2015) Morphological Analysis for Unsegmented Languages using Recurrent Neural Network Language Model, EMNLP, 2015
To be written

### 統計的手法：文字ベース
#### (Neubig 2011) Pointwise prediction for robust, adaptable Japanese morphological analysis, NAACL-HLT, 2011
To be written

### ニューラル手法：文字ベース
#### (Kitagawa 2017) Long Short-Term Memory for Japanese Word Segmentation, arXiv, 2017
- 概要：JWS に NN を適用した数少ない研究．BCCWJ (ClassA) で F値 98.42 で KyTea (Neubig 2011) を上回る．
- モデル：features -> LSTM layer -> linear+softmax layer (下図)
- 素性：文字，文字 n-gram (n=2,3)，文字種の embedding；辞書 (訓練データの語彙) に基づく0/1値ベクトル
- 学習：cross entropy loss
- 外部資源：なし
<img src="https://github.com/hs0041/nlp_survey/blob/master/images/kitagawa2017.png" width="550">

## 中国語単語分割 (CWS)
### 統計的手法
#### (Tseng 2005)

- To be written

### ニューラル手法：文字ベース
#### (Zheng 2013) Deep Learning for Chinese Word Segmentation and POS Tagging, EMNLP, 2013
- 概要：中国語単語分割+品詞付与において，素性エンジニアリングの不要な NN に基づく手法を提案．CTB3 の品詞付与において，非 NN の STOA を超える F値 91.82 を達成．
- モデル：features -> linear layer -> linear+CRF layer (下図)
- 素性：文字の embedding
- 学習：Sentence-level log likelifood；Perceptron-style algorithm
- 事前学習：SENNA で学習した文字 unigram ベクトルを使用
- 外部資源：Sina news (embedding の事前学習)
<img src="https://github.com/hs0041/nlp_survey/blob/master/images/zheng2013emnlp.png">

#### (Chen 2015) Long Short-Term Memory Neural Networks for Chinese Word Segmentation, EMNLP, 2015
- 概要：CWS において，長距離の依存関係を考慮した手法として LSTM に基づく手法を提案．Linear layer に入力する LSTM の隠れベクトルのウィンドウはサイズ1 (注目する文字のみ) が最良で，サイズ3に増やた実験では F値 が収束せずサイズ1よりも劣っている．SIGHAN2005 PKU において F値 96.5 で STOA を達成．ただし，(Cai 2016) によると辞書なしでは 94.8 止まり．
- モデル：features -> LSTM layers -> linear+CRF layer (下図は実験で最良であった2層 LSTM に基づくモデル)
- 素性：文字，文字 bigram の embedding
- 学習：max-margin loss
- 事前学習：word2vec で学習した文字 unigram ベクトルを使用．文字 bigram は unigram の平均で初期化．
- 外部資源：Chinese Wikipedia (embedding の事前学習)；イディオム辞書 (構築方法不明，文字列を置換する前処理)
<img src="https://github.com/hs0041/nlp_survey/blob/master/images/chen2015emnlp_lstm2.png">

#### (Chen 2017a) A Feature-Enriched Neural Model for Joint Chinese Word Segmentation and Part-of-Speech Tagging, IJCAI, 2017
- 概要：中国語単語分割+品詞付与の結合タスクに対し，CNN と LSTM を併用したリッチな素性に基づく手法を適用．SIGHAN2008 CTB において CNN+Highway+BLSTM が F値90.39 で最良 (BLSTM のみ 89.63，CNN のみ 88.70，CNN+Highway のみ 90.24)．
- モデル：features -> CNN / Highwey layer -> BiLSTM layer -> linear+CRF layer (下図)
- 素性：文字，文字 bigram の embedding
- 学習：max-margin loss
- 事前学習：word2vec で学習した文字 unigram ベクトルを使用．文字 bigram は unigram の平均で初期化．
- 外部資源：なし (embedding の事前学習には各データの訓練データを使用)
- マルチタスク：単語分割+品詞付与 (結合ラベル：両タスクのラベルを結合したラベルを予測)
<img src="https://github.com/hs0041/nlp_survey/blob/master/images/chen2017ijcai.png">

#### (Chen 2017b) DAG-based Long Short-Term Memory for Neural Word Segmentation, arXiv, 2017
- 概要：CWS において，単語の情報を組み込んだ文字ベースモデルを提案．単語の DAG を構築し，該当文字を含む長さの異なる複数の単語に対応する複数の忘却ゲート，セルを有する DAG-LSTM を提案し，通常の (Bi-)LSTM を超える精度を確認．訓練データ中の単語を一定確率で未知語とみなす dropout も提案し有効性を示している．
 DAG-LSTM 
- モデル
  - features -> Bi-LSTM or Bi-DAG-LSTM -> CRF layer
  - 訓練データの語彙を基に，文ごとに可能な単語の遷移を列挙した DAG (Directed Acyclic Graph) を構築 (下図)．DAG を利用し，注目する文字を終端/先頭とする複数の単語の embedding に対応する複数の忘却ゲート，セルを有する DAG-LSTM を提案
- 素性：文字，文字 bigram (-1:0, 0:1 両方) の embedding
- 学習：max-margin loss
- 事前学習：word2vec で学習した embedding ((Chen 2015) と同様に文字と文字 bigram?)
- 外部資源：Chinese Wikipedia (embedding の事前学習)
- その他：一定確率で単語に <UNK> を割り当てる In-vocabulary (IV) word dropout を使用
<img src="https://github.com/hs0041/nlp_survey/blob/master/images/chen2017arxiv.png">

#### (Shao 2017) Character-based Joint Segmentation and POS Tagging for Chinese using Bidirectional RNN-CRF, arXiv, 2017
- 概要：中国語単語分割+品詞付与の結合タスクに対し，文字 n-gram に加えて部首，文字画像の素性を用いた手法を適用．部首素性，画像素性ともデータにより精度向上と低下の両方のケースがあったが，悪影響が小さく計算コストの小さい部首素性が最終的に使われている．CTB5 での単語分割+品詞付与において F値94.38 (ensemble 4 models) で STOA．
- モデル： features -> BiGRU layer -> CRF layer (下図)
- 素性：文字，文字 n-gram (n=2~5)，部首の embedding；CNN による文字画像素性
- 学習：言及なし (sentence-level log likelifood?)
- 事前学習：GloVe で学習した文字 unigram ベクトルを使用
- 外部資源：Wikipedia，Sogou News Corpora (embedding の事前学習)
- マルチタスク：単語分割+品詞付与 (結合ラベル)
- その他：複数モデルのスコアを平均した ensemble decoding を使用
- 実装：https://github.com/yanshao9798/tagger
<img src="https://github.com/hs0041/nlp_survey/blob/master/images/shao2017.png">

#### (Zhou 2017) Word-Context Character Embeddings for Chinese Word Segmentation, EMNLP, 2017
- 概要：CWS において，skip-gram よりも複雑な文字 embedding の事前学習方法を提案し，精度向上．パラメータの各種事前学習方法を比較し，「baseline (事前学習なし) ≒ self-training < tri-training (他モデルの自動分割データで事前学習) ≒ skip-gram < WCC embedding」という結果を得ている．CTB6 において F値 96.2，SIGHAN2005 MSR において F値 97.8 でともに STOA．
- モデル
  - Baseline：features -> linear layer -> BLSTM layer -> linear layer (下図)
  - Word-context character （WCC) embedding：negative-sampling を用いて，文字から周辺文字とそれらのラベルを予測するタスクを解き，文脈中の位置ごとに異なる文字 embedding matrix (E_{-k}, ..., E_k) を学習．Bigram embedding も同様に学習
- 素性：文字，文字 bigram の embedding
- 学習：言及なし
- 事前学習：文字，文字 bigram ベクトルを skip-gram または WCC で学習．また，ZPar，ICTCLAS で自動分割したデータでパラメータを tri-training
- 外部資源：Chinese Gigaword，Zhuxian (free Internet novel)
- 実装： https://github.com/zhouh/WCC-Segmentation
<img src="https://github.com/hs0041/nlp_survey/blob/master/images/zhou2017emnlp.png">

### ニューラル手法：単語ベース

#### (Liu 2016) Exploring segment representations for neural segmentation models, IJCAI, 2016
- 概要：CWS と 英語 NERにおいて，NN に基づく Semi-CRF モデルを提案．Semi-CRF では，系列を最大長さ以下の segment の集合に分割し，系列のスコアを segment のスコアの和で定義する (ラベルの遷移は考慮しない)．unit の表現ベクトルから segment の表現ベクトルを得る方法として，RNN，CNN，結合を用いた手法3種類を比較 (それぞれSRNN，SCNN，SCONCATE) し，SRNN と SCONCAT の有効性を確認．
- モデル：Neural Semi-CRF．
  - unit embedding -> linear layer -> BiLSTM layer -> linear layer -> unit representation
  - unit representation -> SComp (SRNN, SCNN or SCONCATE) -> segment representation (下図)
  - Segment representation ○ Segment embedding ○ label embedding -> linear layer -> Semi-CRF layer
- 素性
  - unit embedding (w/ and w/o fine tuning)，segment embedding，label embedding
  - CWS では unit=char，segment=word；NER では unit=word，segment=NE
- 学習：negative log-likelifood
- 事前学習：(Ling 2015) <https://github.com/wlin12/wang2vec> で学習したunit embedding，segment embeddingを使用．segment emebdding の学習には，離散素性に基づく CRF で自動分割したデータを利用．
- 外部資源：CWS では Chinese Gigaword，NER では RCV1 を embedding の事前学習に使用
<img src="https://github.com/hs0041/nlp_survey/blob/master/images/liu2016ijcai.png">

#### (Cai 2016)

- モデル：単語スコア+リンクスコアを計算する NN
  - 単語スコア：WE->weight vector
  - リンクスコア：WE->LSTM->weight vector
- 素性：文字から GCNN (Gated Combination NN) で構成した単語 embedding
- 事前学習：文字 by word2vec
- 学習：beamsearch，max-margin
- ソース：https://github.com/jcyk/CWS (TensorFlow)

#### (Zhang 2016)

- モデル：transition-based; FF
- 素性
  - (recognized) word sequence: word emb -> FF -> LSTM
  - character sequence: char emb ○ char bi-gram emb -> FF -> Bi-LSTM
  - action sequence: action emb -> FF -> LSTM
- 事前学習：文字，文字 bi-gram，単語 by word2vec
- 学習：beamsearch，max-margin
- ソース：https://github.com/SUTDNLP/NNTransitionSegmentor

#### (Yang 2017)

- モデル：transition-based; FF
- 素性
  - imcoming words: char emb -> FF (window 5) and/or Bi-LSTM
  - partial word: char emb (-1:0) ○ length emb
  - recognized words: char emb (-2:-1) -> FF
- 事前学習: FF for 5 window character embeddings
  - Punctuation: 入力5文字の2，3文字目間に括弧があるかを予測
  - Automatically segmented text
  - Heterogeneous training data: 分割基準の異なる複数データ
  - POS data
- 学習：beamsearch，max-margin
- ソース：https://github.com/jiesutd/RichWordSegmentor

#### (Kurita 2017)

- To be written

