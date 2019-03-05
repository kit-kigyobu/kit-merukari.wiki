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
irb(main):001:0> Chat.chat_types
=> {"parchase"=>0, "exhibit"=>1}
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

