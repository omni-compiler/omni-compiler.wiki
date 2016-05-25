# Issueについて
## はじめに
Issueを用いてomni compilerの下記に関するチケット管理を行う．
* omni compilerで発見したバグの報告
* omni compilerに追加したい新機能
* omni compilerの既存の機能の強化

Issueを操作するにはGitHubのアカウントが必要である．そのため，まずGitHubにアカウントを作成し，そのアカウントを管理者（中尾）に連絡する．

## Issueの操作の流れ
1. [Issueのページ](https://github.com/omni-compiler/omni-compiler/issues)を開く
2. 「New Issue」をクリックし，内容を記述する
3. 適切なラベルを選択し，「Submit new issue」をクリックする
4. そのIssueが完了したら，最初にそのIssueを発行した人を@で指定して，確認を促す
5. 最初にそのIssueを発行した人は，Issueの完了を確認してからcloseする

## 詳細
* 担当者が明確な場合は、@を使ってそのIssueの担当者を指定する
* Issue作成時には、下記の3種類のタグのすべてをつける
    * 優先度：高・中・小
    * 箇所：C_Front・F_Front・C_Runtime・F_Runtime・C_Trans・F_Trans・Build_System・Unknown
    * 種別：バグ・新規開発・機能強化
* バグ報告のIssueの場合、下記の情報を記述する
    * どのマシンで試したか
    * omni-compiler、gcc、mpiccのバージョンは？
    * 不具合を起こす最小コード
* 可能な場合は，omni-compilerの./test/以下にテストを追加する
* Issueに対して「新規作成」・「コメントを返信」・「Close」の処理を行うと、xmp-devメーリングリストに情報が投稿される