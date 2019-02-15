### 1. githubのアカウントを作る
作り終わったらアカウント名をslack #merukari-devにはる！
  
  
メールにきたgithunメールから、accept or deniedを押して、承認ボタンを押す  


### 2. git bashをinstallする。
https://git-scm.com/downloads  
↓インストール解説  
https://eng-entrance.com/git-install

### 3. git bashを起動
黒い画面に色のついた文字が出たらOK

### 4. コマンド操作で、ソースを落としたい場所まで行く
cdコマンド：フォルダ間の移動  
lsコマンド: 現在のフォルダのファイル名を一覧表示  
EX) Desktop, Documents  

### 5. 名前とメールアドレスを登録
2. ユーザー名を設定する。
    ```git config --global user.name "chatanisota" ```

2. メールアドレスを設定する
    ```git config --global user.email newpc1271@hotmail.co.jp```

※ユーザ名、メールアドレスはgithubの自分のアカウントと同じにしてください  
※メールでプロジェクト参加の承認ボタンを押してないとだめ(方法０)  

### 6. git clone 
```git clone https://github.com/kit-kigyobu/kit-merukari.git```

### 7. remote名設定
```git remote add origin https://github.com/kit-kigyobu/kit-merukari.git```

### 8. git pushできればOK
```git push origin master```  
```Everything up-to-date```

#### 学校で行うためには以下の設定が必要な場合がある。  
##### 学校→自宅  
```
[git bash]  
git config --global http.proxy http://proxy.cis.kit.ac.jp:8080  
git config --global https.proxy https://proxy.cis.kit.ac.jp:8080  
```
  
##### 自宅←学校  
```
[git bash]  
git config --global --unset http.proxy  
git config --global --unset https.proxy  
```