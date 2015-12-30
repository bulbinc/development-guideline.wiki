# Gem 

- Use gem 'annotate' to show schema in code
  - http://techracho.bpsinc.jp/ikeda-kazuyuki/2014_08_29/18876

# How to add annotation / comment

example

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

# Check TODO

TODOやFIXMEなどがコードに残っていないかチェックする為のコマンド
定期的に確認or自動化しましょう

```
$ rake notes
```

http://blog.eiel.info/blog/2013/01/19/rake-note-on-rails/