# Issueについて
## 作り方の概要
仕様案の作成にはGitHubのアカウントが必要である．そのため，まずGitHubにアカウントを作成し，そのアカウントを管理者（中尾）に連絡する．その後，下記の作業を行う．

1. [Issueのページ](https://github.com/omni-compiler/omni-compiler/issues)を開く
2. 「New Issue」をクリックし，内容を記述する
3. 適切なラベルを選択し，「Submit new issue」をクリックする

## 作り方の詳細
* 担当者が明確な場合は、@を使ってそのIssueの担当者を指定する
* Issue作成時には、下記の3種類のタグのすべてをつける
    * 優先度：高・中・小
    * 箇所：C_Front・F_Front・C_Runtime・F_Runtime・C_Trans・F_Trans・Unknown
    * 種別：バグ・新規開発・機能強化
* バグ報告のIssueの場合、下記の情報を記述する
    * どのマシンで試したか
    * omni-compiler、gcc、mpiccのバージョンは？
    * 不具合を起こす最小コード
* 新しい機能を作成した場合もしくはバグフィックスを行った場合、必ずテストを追加する

## その他
* 最初の投稿者はIssueが解決したのを確認した後、IssueをCloseする
* Issueに対して「新規作成」・「コメントを返信」・「Close」の処理を行うと、xmp-devメーリングリストに情報が投稿される