# Pull Requestを出すまでのフロー

## 前提
- [Github Flow](https://gist.github.com/Gab-km/3705015)と[GIt Flow](http://danielkummer.github.io/git-flow-cheatsheet/index.ja_JP.html)をベースにしています。

|Branch|Role|Description|Example|
|:----:|:----:|:----:|:----:|
|master|保存用|リリースの度にreleaseブランチをマージします||
|develop|開発用ベースブランチ|staging/integration環境に反映されます||
|feature/{issue_number}_{short_description}|開発ブランチ|このブランチをコミットしてPR出してください。1 issue 1 branchが基本です|feature/1_login|
|feature/fix/{issue_number}_{short_description}|PR用のブランチとして使用したりもします。これを使う場合は上のブランチは開発用、本ブランチはPR用となります|feature/fix/1_login|
|release_v{version}|リリース用調整ブランチ|リリースの為に作業する際に使います。生存期間は相当短いブランチです。releaseしたら、masterにマージします|release_v1.0.0|
|hotfix_{xxx}|緊急バグフィックス用ブランチ|使ったり使わなかったり|hotfix_2_login_error|

**要はちゃんとブランチ切ってカキカキしてプルリクだそうねってことです。**

## フロー
1. Issue を作る (コードを書く前に十分に議論、設計をする)
2. Branch を作る
3. コードを書いて幾つか Commit を重ねる
4. [WIP]でPull Requestを出す。 (この時何が終わってないのかも書くと良い)
5. レビュアーをAssignする。 (相談事があるときはここで相談する)
6. コードを書き進める
7. 終わったら、[WIP]を外し、レビューアーをmentionする
8. レビューを受け、コードを修正する
9. レビューも終わり、テストが通っていたらマージされる
10. デプロイ
11. デプロイ後の確認
※ 問題の大きさが小さい時は適宜省略して運用してます

## 1. Issueを作る

- 大きなプロジェクトになる場合、まずはIssueを立て、しっかり方針や、やる内容、設計などを検討すること。
- 大きな議論はPull Requestよりも最初のIssueの時点でやってしまうほうが良い。コードを書かれると根本の指摘がしにくくなる。また、コードの指摘とそもそもの議論が混じるととわかりにくくなる。
- Bugも、Errorも基本的にはIssueになっているので、すごく細かいPull Request以外はすべて元になるIssueがある状態が保たれるようにすると良い。

### 良い Issue の書き方

- 専門知識がなくても、わかりやすいタイトルを付ける
- WHYを書く
- 今ここにいない人のことも考える
  - 新入社員、他のチームで近い部分を変更する人、1年後のすでに他人となった自分
- git blameや検索で、後で見られることも実際何度もあった

```
例

Title: Terraformの導入  <- x
->
Title: AWSの設定をコードで管理できるようにする <- o
Terraformのことは内容に書いていく。具体的には以下。

## WHY
- AWSでコンソールポチポチを無くしたい
- 属人性を排除したい

## WHAT

[Terraform](https://www.terraform.io/)を使ってAWSの設定をコード化する
まずは、RDSの設定から置き換える。
```

## 2. Branchを作る

### まずは
- masterを最新状態にする(前提)
- developを最新状態にする
- git checkout master && git pull origin master && git fetch -p origin
  - fetch -p originにすることで、周りの人が進めているブランチもいい具合にフェッチできる

### ブランチを切る

```
git checkout -b feature/10_hogetest
```

**feature/{issue_number}_<branch_short_description>**

- ブランチ名は、commitメッセージとは異なり、add_hogehoge, fix_hogehogeみたいな文法的に正しい名前より、キーワードを_でつなぐみたいな名前のほうが、補完も効きやすくわかりやすい。add_やfix_などで4文字取るのは無駄だしprefixがかぶりやすくなるので補完の妨げになる。

## 3. コードを書いて幾つか Commit を重ねる

### Before commit 

- 鍵など秘匿情報を上げない用に注意
- 注意しても上る可能性があるので、以下をGitに設定して、自動管理
  - [[Git] 鍵などの秘匿情報をgitに上げない為のスクリプトを全プロジェクトに適用させる](http://qiita.com/satomin/items/82af7ef9db286f4b2632)

### コミットの単位

- 大きすぎるよりは小さすぎるほうが良い
- 1つの機能のまとまり = 1 Pull Requestぐらいが良い。
- 理想的には、以下の様なことが守られていると良い。
  - 1つの"作業"のまとまりである
  - 逆に言えば、複数の作業を同時にしない
  - **特に、リファクタと機能追加を同時にしない**
  - どこをとっても、実行可能である
- 実際、Typoとかちょっとしたバグが有るときは、気にせずに、FixのCommitを重ねて良い
- 機械的に生成した時は、生成のコマンドだけで1つのコミットにして、書き換えた部分は別コミットにする

### コミットメッセージの書き方

```
例: Add deleted_at column to users, Fix #1234
```

- 1文字目は大文字、動詞の原形を用いる
- ピリオドは付けない
- 詳細が書きたい場合は、空行を入れたあとに何行でも書くことができるが、詳細を書かないといけないぐらいならもっと小さくコミットしておいたら良いことが多い。
- **また、実際コミットメッセージの詳細はあまり読まれないので、重要な詳細はPull Requestに書いたほうが価値が高い。**

### 参考

- [How to Write a Git Commit Message - Chris Beams](http://chris.beams.io/posts/git-commit/)
- [Writing good commit messages · erlang/otp Wiki · GitHub](https://github.com/erlang/otp/wiki/Writing-good-commit-messages)
- [提言: コミットメッセージの一行目には要求仕様を書け](http://qiita.com/magicant/items/882b5142c4d5064933bc)

### TODOメッセージの書き方

```
hoge.rb
# TODO(sasaki maiko): Remove this method after 2015/08/01
def hoge
  @fuga += 1  # NOTICE(sasaki maiko): To avoid hoge gem bug, See #12345 
end
```
- #のあとに空白を一つ開ける。
- 同じ行にコメントを書く場合は、2つ空白をあけるのがGoogle流。少し読みやすいし、" #"で検索すると確実にコメント行を見つけられるという微妙な嬉しさがあるので僕は好き。
- コメントの出だしは、TODO(ユーザー名):, WARNING(ユーザー名):, NOTICE(ユーザー名)などにすると良い。
  - 恒久的に使えるコメントは、こういう形式じゃなく普通に以下でよい

```
# comment message
```

- ユーザー名には基本的にはTODOを書いた人(自分)を入れる。担当者が明確に決まっている場合のみ、その人を書いておく。
- 基本的にTODOやNOTICEなどは、放置されたり、原因が修正されていたりする。そのため、後々になってこのコードをさわる人が判断できる情報などを書いてあげると親切。:
  - 誰に聞いたらこの問題がわかるのか
  - いつまでにやるTODOなのか
  - 詳細が書かれたリンクやIssue ID

## 4. [WIP]でPull Requestを出す。

- [WIP] とは Working In Progress の略
- コードが書き終わらないタイミングでもPull Requestを出してしまうことで、早い段階で周りに自分のやっていることを示し、方向修正やアドバイスを貰うことができる。
  - **ただの保存用・自分用にPRを出すのはダメ工ｴｴｪｪ(´д｀)ｪｪｴｴ工**
- **PRの先はdevelop**。
- 大きなプロジェクトはそれ用のbranchを切り(e.g. rails4)、そこにどんどんPull Requestを送る形にする。

## 5. レビュアーをAssignする
- 上記のことを実現するために、このタイミングでレビューアーをassignしてしまうと良い。

## 6. コードを書き進める

- この工程が長くかかる場合や、レビューが議論になってしまってボールがどちらにあるのかわかりにくくなる場合がある。その場合、assigneeをauthorの方に付け直すと良い。(これは多くの場合レビューアーの方がやる)
- 議論が複雑になってしまった場合、こうやってassigneeを付け替えあってボールがどちらにあるのか明確にするのが、ベストプラクティス。

## 7. 終わったら、[WIP]を外し、レビューアーをmentionする

- AssignのタイミングでNotificationがすでに飛んでしまっているので、またメンションすると良い。
```
@satomi (xxの実装も終わりました。)レビューお願いします。
```

- 一度見てもらっている場合は、新しく何をしたかも書いてあげると親切。

### ワンポイント: Pull Requestのマージと同時にIssueを閉じる方法

- commitメッセージ、Pull Requestのメッセージ、もしくはPull Requestのコメントで、issue idの前にfixかcloseが含まれていると、Pull RequestがマージされたタイミングでIssueも同時に閉じられることになる。
なので、完成したタイミングでIssueが閉じれる場合、どこかに以下の様に書くといい。

```
Fix #1234
fix #1212
To close #3456
close #1121
```

## 8. レビューを受け、コードを修正する

- ロジック的に正しいか、読みやすいか、スタイルガイドに従っているかなどをチェックする。

### 一段上のレビューをするために

#### Code Smell: コードの不吉なにおい

```
コードの臭い - Wikipedia
リファクタリング「コードの不吉なにおい」
・重複したコード
・長すぎるメソッド
・巨大なクラス
・多すぎる引数
・変更の発散 ( 変更箇所が特定できない )
・変更の分散 ( 変更を行うたびにあちこちのクラスが少しずつ書き換わる )
・属性、操作の横恋慕 ( あるメソッドが自分のクラスより、他のクラスに興味を持つ )
・データの群れ ( 複数個のデータがグループで出現 )
・基本データ型への執着
・スイッチ文
・パラレル継承 ( 新たなサブクラスを定義するたび、別の継承木にもサブクラスを追加しな
ければいけない )
・怠け者クラス ( 十分な仕事をしないクラス )
・疑わしき一般化 ( いつかこの機能が必要になるさ )
・一時的属性 ( インスタンス変数の値が、特定の状況でしかセットされない )
・メッセージの連鎖 ( 連鎖の構造に依存 )
・仲介人 ( メソッドの大半が委譲しているだけのクラス )
・不適切な関係
・クラスのインターフェース不一致
・未熟なクラスライブラリ
・データクラス
・接続拒否 ( 継承した操作、属性が利用されず混乱が引き起こされている )
・コメント ( 非常にわかりにくいコードを補うためのコメント )
```

#### ベストプラクティス

- やり過ぎもいけない
  - cf. 重複したコード vs 疑わしき一般化
- Railsの場合は特に、名前の付け方、過度なメタプログラミングをしない(DSLを作らない)ことに注意
  - => その設計が解消する複雑性と、もたらす複雑性を比較しよう。
- 答えは一つじゃない！
  - => 疑問に思ったら二人で悩まず、みんなに意見を聞いてみよう。
- **自分の方針に固執せず、その人なりの工夫や方向性は参考になる！**
- その他: **宗教論争は出来る限りしない**

```
例えば、rubyのカッコを着けるか着けないか
=> どちらでもいいものは、どちらでもマージしている。
=> ファイルの前後見て、統一感が出るようにしよう。
逆に明確なメリット・デメリットがあるものはソース(情報源)とともに指摘してあげよう。
```

- その他レビューのコツ
  - [コードレビューの際に気をつけること](http://qiita.com/awakia/items/8344ba751426e386e0f5)

## 9. レビューも終わり、テストが通っていたらマージされる

- 大きさや、その後の確認の必要性により、以下の2通りのどちらかが行われる。
  - マージしてもらう
  - LGTMのみもらい、マージとデプロイは自分でやる
- **基本的には勝手にマージしないこと**
- マージされたら出来る限り早くデプロイしてしまうと良い。

## 10. デプロイ

現在airbnb-clonesでは、Herokuを利用してる。また、CIは未実装。
将来的にAWSへの移行を考えているが、現在は以下の対応をとっている。

|from -> to| how to deploy | note |
|:----:|:----:|:----:|
|local -> integration| after merge, PR manager deploy| in the future, CI will do this task |
|integration -> staging| use Heroku GUI | now no need staging. But in the future, staging in AWS will be set |
|staging -> production| use Heroku GUI| in the future, capistrano will take this job|

以下参考
### 基本

```
# どんな変更が出るか確認。
$ bundle exec cap prod deploy:diff
# 特にDBの変更などがない場合
$ bundle exec cap prod deploy
```

この後、出した部分のチェックや、HoneyBadgerでエラーが飛んでないかなどをケアする

#### Migrationがある場合

- 基本的にカラムやテーブルの追加Only、または、削除Only にする

##### 追加(add)がある場合

```
$ bundle exec cap prod deploy:pause_before_launch
go/stop と聞かれたら、別Windowで
$ bundle exec cap prod run “rake db:migrate”
$ bundle exec cap prod run “rails r lib/batch/hogehoge”
と必要な作業を行って、元のほうで
go
と打つ。
```

##### 削除(delete)がある場合

```
$ bundle exec cap prod deploy
で普通のデプロイをした後
$ bundle exec cap prod run “rake db:migrate”
$ bundle exec cap prod run “rails r lib/batch/hogehoge”
と必要な作業を行う。
```

#### Renameなどが必要な場合

```
影響が大きい、使用しているユーザーが多い等の場合、Renameをせず、
まず追加をし、
次に削除を行う
そうではない場合、追加と同じ作業を行う
QAにmaster以外のブランチを出す場合

$ bundle exec cap qa deploy[your_name/branch_name]
つまり、普段は、
$ bundle exec cap qa deploy[master]
の命令が流れている。
```

## 11. デプロイ後の確認

- 実際にProductionで意図したとおり機能が動いていることを確認する

# References
- [完璧なプルリクの書き方を教えるぜ](http://qiita.com/umanoda/items/93aec41213f8e3ce14c8)
- https://github.com/blog/1943-how-to-write-the-perfect-pull-request

# Attention
- 基本的には、わかりやすく、礼儀正しく、お互いをリスペクトして、喧嘩しないようにやりましょう。
- 指摘に関しては、下手に疑問形にすると嫌味っぽくなるし、素直にこうしたほうが良いと言ったほうがわかりやすくて良い場合も多い。
