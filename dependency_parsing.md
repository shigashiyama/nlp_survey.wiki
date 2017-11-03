# 依存構造解析のサーベイ

## 日本語 (単語) 依存構造解析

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
<img src="https://github.com/hs0041/nlp_survey/blob/master/images/kurita2017acl.png">

## 英語依存構造解析

## References
#### 中国語
- S. Kurita et al., Neural joint model for transition-based chinese syntactic analysis, ACL, 2017, http://www.aclweb.org/anthology/P17-1111