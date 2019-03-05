rubyにはenumという概念がなく、railsで追加されたenumを使うほかない。
javaやC言語のenumは、ソースコード全体で使用されるのに対し、
railsのenumはModelの一つのメソッドのように取り扱われる。
（ソースコード全体では使用しない）
  
### enumの定義方法
例えば以下のようなテーブルを作りたいとする。
```
User (
 id : integer
 name : string
 sex : ここに性別（男・女・その他）をつくりたい。
)
```
この場合、`sex`にenumはrailsでは使用できないのでintegerを使用する。
```
User (
 id : integer
 name : string
 sex : integer
)
```
このテーブルを用意した後、`rails db:migrate`して  
モデルUser.rbの中にenumを追加する。
```
class Chat < ApplicationRecord
    enum sex_type: {man:0, woman:1, none:2}
end
```
これで、sex_typeというenumが定義できた。（sexカラムとはなにもつながっていない）  
ためしに`rails console`でsex_typeを確認してみよう。
```
$ rails console
Loading development environment (Rails 5.2.2)
irb(main):001:0> User.sex_types
=> {"man"=>0, "woman"=>1, "none"=>2}
```

### enumを使って、select_tagを使う
select_tagは、セレクトボックスを表示するrailsの機能である。  
以下のようにして、viewに実装することができる。  
  
例）「PAPA」「MAMA」のセレクトボックスを実現
view.rb ↓
```
<%= form_tag("/chats/#{@transaction.id}/send_chat") do %>
  
  <%= select_tag("chat_type",
    options_for_select([['PAPA',1],['MAMA',2]]),
  %>

  <%= submit_tag("send") %>
<% end %>
```
HTML↓
```
<form action="/chats/12/send_chat" accept-charset="UTF-8" method="post">
  <select name="chat_type" id="chat_type" class="select-default">
    <option value="1">PAPA</option>
    <option value="2">MAMA</option></select>
  <input type="submit" name="commit" value="send" data-disable-with="send">
</form>
```
では、これをsex_typeで書き換えてみよう。  
`User.sex_types`で`{"man"=>0, "woman"=>1, "none"=>2}`で書き換えられる。  
これは、`options_for_select`に使えない。  
`User.sex_types.to_a`で、`[["man",0],["woman",1],["none",2]]`で書き換えられる。  
これは、`options_for_select`に使える。  
  
  
```
<%= form_tag("/chats/#{@transaction.id}/send_chat") do %>
  
  <%= select_tag("chat_type",
    options_for_select(User.sex_types.to_a),
  %>

  <%= submit_tag("send") %>
<% end %>
```
```
<form action="/chats/12/send_chat" accept-charset="UTF-8" method="post">
  <select name="chat_type" id="chat_type" class="select-default">
    <option value="1">man</option>
    <option value="2">woman</option>
    <option value="3">none</option></select>
  <input type="submit" name="commit" value="send" data-disable-with="send">
</form>
```
これで、英語の表示、送信は数字となる。

### 日本語で表示したい