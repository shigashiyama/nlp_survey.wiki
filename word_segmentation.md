# 日本語・中国語単語分割のサーベイ

## 日本語単語分割 (JWS)
### 統計的手法

日本語における単語分割は，形態素解析として品詞付与と同時に行うことが多い．統計的手法に基づく代表的な形態素解析ツールには，MeCab (Kudo 2004)，kytea (Neubig 2011)，JUMAN (Kurohashi 1994)/JUMAN++ (Morita 2015) がある．

MeCab，JUMAN/JUMAN++では，形態素辞書 (単語と品詞の対を1エントリとする辞書) に基づき単語分割と品詞推定を同時に行う． 入力文に対する単語ラティスを辞書を基に構築し，スコアが最大となるラティス上のパスを求めることで，最適な単語・品詞対の系列を出力する． なお，JUMAN の後継である JUMAN++ では，ラティス上のパスのスコアの計算に RNNLM (Recurrent Neural Network Language Model) を利用している．

KyTeaでは，単語分割と品詞付与をパイプライン的に解く．文字列を入力に単語境界ラベルを推定することで単語分割を行い，得られた単語列を入力に品詞ラベルを推定することで品詞付与を行っている．

### ニューラル手法：文字ベース
#### (Kitagawa 2017) Long Short-Term Memory for Japanese Word Segmentation, arXiv, 2017
- 概要：JWS に NN を適用した数少ない研究．BCCWJ (ClassA) で F値 98.42 で KyTea (Neubig 2011) を上回る．
- モデル：embedding layer -> LSTM layer -> linear+softmax layer (下図)
- 素性：文字，文字 n-gram (n=2,3)，文字種の embedding；辞書 (訓練データの語彙) に基づく0/1値ベクトル
- 学習：cross entropy loss
- 外部資源：なし
<img src="https://github.com/hs0041/nlp_survey/blob/master/images/kitagawa2017.png" width="550">

## 中国語単語分割 (CWS)
### 統計的手法
#### (Tseng 2005)

- To be written

### ニューラル手法：文字ベース
#### (Chen 2015) Long Short-Term Memory Neural Networks for Chinese Word Segmentation, EMNLP, 2015
- 概要：長距離の依存関係を考慮した単語分割として，LSTM に基づくモデルを提案．Linear layer に入力する LSTM の隠れベクトルのウィンドウはサイズ1 (注目する文字のみ) が最良で，サイズ3に増やた実験では F値 が収束せずサイズ1よりも劣っている．SIGHAN2005 PKU において F値 96.5 で STOA を達成．ただし，(Cai 2016) によると辞書なしでは 94.8 止まり．
- モデル：embedding layer -> LSTM layers -> linear+CRF layer (下図は実験で最良であった2層 LSTM に基づくモデル)
- 素性：文字，文字 bigram の embedding
- 学習：max-margin loss
- 事前学習：word2vec で学習した文字 unigram ベクトルを使用．文字 bigram は unigram の平均で初期化．
- 外部資源：Chinese Wikipedia (embedding の事前学習)；イディオム辞書 (構築方法不明，文字列を置換する前処理)
<img src="https://github.com/hs0041/nlp_survey/blob/master/images/chen2015emnlp_lstm2.png">

#### (Chen 2017) A Feature-Enriched Neural Model for Joint Chinese Word Segmentation and Part-of-Speech Tagging, IJCAI, 2017
- 概要：中国語の単語分割+品詞付与の結合タスクにおいて，CNN と LSTM を併用したリッチな素性に基づくモデルを提案．SIGHAN2008 CTB において CNN+Highway+BLSTM が F値90.39 で最良 (BLSTM のみ 89.63，CNN のみ 88.70，CNN+Highway のみ 90.24)．
- モデル： embedding layer -> CNN / Highwey layer -> BiLSTM layer -> linear+CRF layer
- 素性：文字，文字 bigram の embedding
- 学習：max-margin loss
- 事前学習：word2vec で学習した文字 unigram ベクトルを使用．文字 bigram は unigram の平均で初期化．
- 外部資源：なし (embedding の事前学習には各データの訓練データを使用)
- マルチタスク学習：単語分割+品詞付与 (結合ラベル：両タスクのラベルを結合したラベルを予測)
<img src="https://github.com/hs0041/nlp_survey/blob/master/images/chen2017ijcai.png">

#### (Liu 2016)

- モデル：Neural Semi-CRF
  - Input rep：unit embedding -> FF-BLSTM-FF
  - Segment rep：input rep -> SComp (SRNN, SCNN or SCONCATE)
  - Segment rep + Segment emb + label emb -> FF
- 素性
  - unit embedding (w/ and w/o fine tuning)，segment embedding，label embedding
  - CWS: char, word / NER: word, NE
- 事前学習：unit and segment embeddings by (Ling 2015)

#### (Chen 2017)

- モデル
  - Bi-DAGLSTM-CRF
  - 訓練データの語彙リストから DAG (単語ラティス) を構築．
    該当文字を終端とする複数の単語の embedding に対応する複数の忘却ゲート，セルを有する DAG−LSTM を使用．
- 素性：文字，文字 bi-gram (-1:0, 0:1)
- 事前学習： word2vec
- 学習：max-margin
- その他：In-vocabulary word dropout - 一定確率で単語に <UNK> を割り当てる

#### (Shao 2017)

- モデル：Bi-GRU-CRF
- 素性：文字，文字 n-gram (n=2~5)，部首，文字画像 (CNN 利用)
- 事前学習：文字 unigram by GloVe
- マルチタスク：単語分割+品詞付与 (結合タグ)
- その他：ensemble decoding (複数モデルの平均スコア)
- ソース：https://github.com/yanshao9798/tagger

#### (Zhou 2017)

- To be written

### ニューラル手法：単語ベース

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

## References

### JP:Statistical
- T. Kudo, Applying Conditional Random Fields to Japanese Morphological Analysis, EMNLP, 2004
- G. Neubig, Pointwise prediction for robust, adaptable Japanese morphological analysis, NAACL-HLT, 2011
- S. Kurohashi, Improvements of Japanese morphological analyzer JUMAN, Proceedings of the Workshop on Sharable Natural Language Resources, 1994
- H. Morita, Morphological Analysis for Unsegmented Languages using Recurrent Neural Network Language Model, EMNLP, 2015

### JP:Neural
- Y. Kitagawa, Long Short-Term Memory for Japanese Word Segmentation, arXiv, 2017

### ZH:Statistical

- H. Tseng, A conditional random field word segmenter for Sighn bakeoff 2005

### ZH:Neural:Character-based
- X. Chen, Long Short-Term Memory Neural Networks for Chinese Word Segmentation, EMNLP, 2015
- X. Chen, A Feature-Enriched Neural Model for Joint Chinese Word Segmentation and Part-of-Speech Tagging, arXiv, 2016
- Y. Shao, Character-based Joint Segmentation and POS Tagging for Chinese using Bidirectional RNN-CRF, arXiv, 2017
- X. Chen, DAG-based Long Short-Term Memory for Neural Word Segmentation, arXiv, 2017
- H. Zhou, Word-Context Character Embeddings for Chinese Word Segmentation, EMNLP, 2017

### ZH:Neural:Word-based
- D. Cai, Neural Word Segmentation Learning for Chinese, ACL, 2016
- M. Zhang, Transition-Based Neural Word Segmentation, ACL, 2016
- Y. Liu, Exploring segment representations for neural segmentation models, IJCAI, 2016
- J. Yang, Neural Word Segmentation with Rich Pretraining, ACL, 2017
- S. Kurita, Neural joint model for transition-based chinese syntactic analysis, ACL, 2017

### Others
- Ling, Two/too simple adaptations of word2vec for syntax problems, NAACL, 2015