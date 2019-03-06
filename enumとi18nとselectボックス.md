rubyにはenumという概念がなく、railsで追加されたenumを使うほかない。  
javaやC言語のenumは、ソースコード全体で使用されるのに対し、  
railsのenumはModelの一つのメソッドのように取り扱われる。  
（ソースコード全体では使用しない）  
___

### 1.enumの定義方法  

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

___
### 2.enumを使って、select_tagを使う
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

___
### 3.日本語で表示したい
i18nという機能を使って、英語を日本語表記にする。  
これは、enum以外でのいろいろ使用できるので、覚えておくと役に立つ。  
まず、enumの日本語を定義する。  
\config\locales\ja.yml  
```
ja:
  enums:
    user:
      sex_type:
        man: 男
        woman: 女
        none: その他
```
↑インデントの位置も重要なので、勝手にtabとかしない  

ためしに`rails console`でsex_typeのi18nを確認してみよう。
```
$ rails console
Loading development environment (Rails 5.2.2)
irb(main):001:0> User.sex_types_i18n
=> {"man"=>"男", "woman"=>”女”, "none"=>"その他"}
```
keyはそのままで、valueが日本語となる。（0,1,2は調べることができない！）

そこで、ruby関数mapと、i18n搭載のt関数（日本語変換）を上手に駆使して  
以下のように、keyだけが日本語になるようにする。  
```
User.sex_types.map { |key, value| [I18n.t("enums.user.sex_type.#{key}"), value] }
=> {"男"=>0, "女"=>1, "その他"=>2}
```
これで、select_tagはOK！！
```
<%= form_tag("/users/#{@id}/new") do %>

  <%= select_tag("sex_type",
    options_for_select(User.sex_types.map { |key, value| [I18n.t("enums.user.sex_type.#{key}"), value] }),
    {class: "select-default"})
  %>

  <%= submit_tag("send") %>
<% end %>
```
```
<form action="/chats/12/send_chat" accept-charset="UTF-8" method="post">
  <select name="chat_type" id="chat_type" class="select-default">
    <option value="1">男</option>
    <option value="2">女</option>
    <option value="3">その他</option></select>
  <input type="submit" name="commit" value="send" data-disable-with="send">
</form>
```

___

## 参考サイト
* [railsのenumとは？](https://qiita.com/katsu105/items/b8de8c12b80cb1a92ed8)
* [i18nの設定方法](https://kimuraysp.hatenablog.com/entry/2016/05/19/233144)
* [i18nとselect_tag](https://morizyun.github.io/ruby/rails-function-enum-select-tag.html)
* [i18nとt関数](https://morizyun.github.io/ruby/rails-function-enum-select-tag.html)
