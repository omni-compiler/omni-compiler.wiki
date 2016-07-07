# Issueについて
## はじめに
Issueを用いてomni compilerの下記に関するチケット管理を行う．
* omni compilerで発見したバグの報告
* omni compilerに追加したい新機能
* omni compilerの既存の機能の強化

Issueを操作するにはGitHubのアカウントが必要である．そのため，まずGitHubにアカウントを作成し，そのアカウントを管理者（中尾）に連絡する．

原則として，Issueを作成した人が，そのIssueを閉じること．

## Issueの作成方法
1. [Issueのページ](https://github.com/omni-compiler/omni-compiler/issues)を開く
2. 「New Issue」をクリックし，内容を記述する
    1. タイトルは簡潔に書くこと
    2. 下記の3種類のラベルのすべてをつける
        * 優先度：高・中・低
        * 箇所：C_Front・F_Front・C_Runtime・F_Runtime・C_Trans・F_Trans・Build_System・Unknown
        * 種別：バグ・新規開発・機能強化
    3. 担当者が明確な場合は、@を使ってそのIssueの担当者を指定する
    4. バグ報告の場合、下記の情報を記述する
        * どのマシンで試したか
        * omni-compiler、gcc、mpiccのバージョンは？
        * 不具合を起こす最小コード
3. 「Submit new issue」をクリックする

## Issueの管理方法
1. Issueが完了したら，最初にそのIssueを発行した人を@で指定して，確認を促す
2. 最初にそのIssueを発行した人は，Issueの完了を確認してからcloseする
    1. 可能な場合は，omni-compilerの./test/以下にテストを追加する