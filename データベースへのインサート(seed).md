seedに以下のコードを代入して、データベースに合わせて変更してください  
`['test1@test.com', '111111', 'テスト太郎']`部分のインサートデータについては
仕様書のマスタに記載してあります。

```
[
  ['test1@test.com', '111111', 'テスト太郎'],
  ['test2@test.com', '222222', 'テスト徹子'],
  ['test1@test.com', '111111', 'テスト太郎'],
  ['test2@test.com', '222222', 'テスト徹子'],
  ['test1@test.com', '111111', 'テスト太郎'],
  ['test2@test.com', '222222', 'テスト徹子'],
  ['test1@test.com', '111111', 'テスト太郎'],
  ['test2@test.com', '222222', 'テスト徹子'],
~~~~~~~~~~~~~~~省略~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
  ['test1@test.com', '111111', 'テスト太郎'],
  ['test2@test.com', '222222', 'テスト徹子']
].each do |mail, pass, name|
  User.create!(
    { email: mail, password: pass, name: name }
  )
```