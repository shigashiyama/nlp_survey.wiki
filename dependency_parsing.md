# 依存構造解析のサーベイ

## 英語・多言語依存構造解析
#### (Chen 2014) A fast and accurate dependency parser using neural networks, EMNLP, 2014
To be written

<img src="https://github.com/hs0041/nlp_survey/blob/master/images/dp/chen2014emnlp.png">

#### (Zhang 2016) Stack-propagation: Improved Representation Learning for Syntax, arXiv, 2016
To be written

<img src="https://github.com/hs0041/nlp_survey/blob/master/images/dp/zhang2016arxiv.png">

#### (Dyer 2016) Recurrent Neural Network Grammars, NAACL, 2016
To be written

<img src="https://github.com/hs0041/nlp_survey/blob/master/images/dp/dyer2016naacl.png">

#### (Andor 2016) Glovally Normarized Transition-Based Neural Networks, ACL, 2016
To be written

#### (Kiperwasser 2016) Simple and accurate dependency parsing using bidirectional LSTM feature representations, TACL, 2016
To be written

<img src="https://github.com/hs0041/nlp_survey/blob/master/images/dp/kiperwasser2016tacl.png">

#### (Chen 2016) Bi-directional Attention with Agreement for Dependency Parsing, EMNLP, 2016
To be written

<img src="https://github.com/hs0041/nlp_survey/blob/master/images/dp/chen2016arxiv.png">

#### (Dozat 2017) Deep Biaffine Attention for Neural Dependency Parsing, ICLR, 2017
To be written

<img src="https://github.com/hs0041/nlp_survey/blob/master/images/dp/dozat2017iclr.png">


#### (Kuncoro 2017) What Do Recurrent Neural Network Grammars Learn About Syntax?, EACL, 2017
To be written

#### (Hashimoto 2017) A Joint Many-Task Model: Growing a Neural Network for Multiple NLP Tasks, EMNLP, 2017
To be written

<img src="https://github.com/hs0041/nlp_survey/blob/master/images/dp/hashimoto2017emnlp.png">

#### (Zheng 2017) Incremental Graph-based Neural Dependency Parsing, EMNLP, 2017
To be written

<img src="https://github.com/hs0041/nlp_survey/blob/master/images/dp/zhen2017emnlp.png">

#### (Zhang 2017) Stack-based Multi-layer Attention for Transition-based Dependency Parsing, EMNLP, 2017
To be written

<img src="https://github.com/hs0041/nlp_survey/blob/master/images/dp/zhang2017emnlp.png">

#### (Kohita 2017) Effective online reordering with arc-eager transitions, IWPT, 2017
To be written


## 日本語 (単語) 依存構造解析
#### (Flannery 2010) A Pointwise Approach to Training Dependency Parsers from Partially Annotated Corpora, JNLP, 2010
To be written

#### (Tanaka 2015) Word-based Japanese typed dependency parsing with grammatical function analysis, IJCNLP, 2015
To be written

#### (Tanaka 2017) Hierarchical Word Structure-based Parsing: A Feasibility Study on UD-style Dependency Parsing in Japanese, IWPT, 2017
To be written

#### (Kawahara 2017) Automatically acquired lexical knowledge improves Japanese joint morphological and dependency analysis, IWPT, 2017
To be written

<img src="https://github.com/hs0041/nlp_survey/blob/master/images/dp/kawahara2017iwpt.png">

## 中国語依存構造解析

#### (Kurita 2017) Neural joint model for transition-based chinese syntactic analysis, ACL, 2017
- 概要：単語分割+品詞付与+依存構造解析の複合タスクに対し，shift/append/reduce-right/reduce-left のアクションを選択することで単語依存構造木を構築していく transition-based 手法を提案．CTB5 の単語分割では SegTag モデルにより F値 98.60，品詞付与では SegTagDep モデルにより F値 94.83，依存構造解析では SegTag+Dep ("+" はパイプライン) モデルで F値 82.60 でいずれも SOTA．
- モデル：features -> MLP+softmax layer
- 素性
  - character and word representation：character n-gram embedding -> BiLSTM layer for n-gram (n=1~4)
  - buffer の文字 (0)，stack の単語 (0,1,2)，stack の単語 (0，1) の子供の単語の representation
- 学習：gold path の negative log likelifood + ビーム内の系列のスコア
- 事前学習:word2vec で学習した文字，単語の embedding を使用
- 外部資源：なし
<img src="https://github.com/hs0041/nlp_survey/blob/master/images/dp/kurita2017acl.png">

## References
### 英語・多言語依存構造解析
- D. Chen and C. Manning, A fast and accurate dependency parser using neural networks, EMNLP, 2014, http://aclweb.org/anthology/D/D14/D14-1082.pdf
- C. Dyer, Recurrent Neural Network Grammars, NAACL, 2016, http://www.aclweb.org/anthology/N16-1024
- Y. Zhang and D. Weiss, Stack-propagation: Improved Representation Learning for Syntax, arXiv, 2016, https://arxiv.org/pdf/1603.06598.pdf
- D. Andor et al., Glovally Normarized Transition-Based Neural Networks, ACL, 2016, https://arxiv.org/pdf/1603.06042.pdf
- E. Kiperwasser and Y. Goldberg, Simple and accurate dependency parsing using bidirectional LSTM feature representations, TACL, 2016, https://arxiv.org/pdf/1603.04351.pdf
- H. Chen et al., Bi-directional Attention with Agreement for Dependency Parsing, EMNLP, 2016, https://arxiv.org/pdf/1608.02076.pdf
- K. Hashimoto et al., A Joint Many-Task Model: Growing a Neural Network for Multiple NLP Tasks, EMNLP 2017, https://arxiv.org/pdf/1611.01587.pdf
- T. Dozat and C. Manning, Deep Biaffine Attention for Neural Dependency Parsing, ICLR, 2017, https://arxiv.org/pdf/1611.01734.pdf
- A. Kuncoro et al., What Do Recurrent Neural Network Grammars Learn About Syntax?, EACL, 2017, https://aclweb.org/anthology/E/E17/E17-1117.pdf
- X. Zheng, Incremental Graph-based Neural Dependency Parsing, EMNLP, 2017, http://www.aclweb.org/anthology/D17-1173
- R. Kohita et al., Effective online reordering with arc-eager transitions, IWPT, 2017, http://aclweb.org/anthology/W17-6313
- Z. Zhang et al., Stack-based Multi-layer Attention for Transition-based Dependency Parsing, EMNLP, 2017, http://aclweb.org/anthology/D17-1175
### 日本語依存構造解析
- Flannery et al., A Pointwise Approach to Training Dependency Parsers from Partially Annotated Corpora, JNLP, 2010, https://www.jstage.jst.go.jp/article/jnlp/19/3/19_167/_pdf
- T. Tanaka et al., Word-based Japanese typed dependency parsing with grammatical function analysis, IJCNLP, 2015
- T. Tanaka et al., Hierarchical Word Structure-based Parsing: A Feasibility Study on UD-style Dependency Parsing in Japanese, IWPT, 2017, http://aclweb.org/anthology/W/W17/W17-6308.pdf
- D. Kawahara et al., Automatically acquired lexical knowledge improves Japanese joint morphological and dependency analysis, IWPT, 2017, http://aclweb.org/anthology/W/W17/W17-6301.pdf
#### 中国語依存構造解析
- S. Kurita et al., Neural joint model for transition-based chinese syntactic analysis, ACL, 2017, http://www.aclweb.org/anthology/P17-1111
