## 1. 自分のPCでHTMLファイルを作成する

### 参考ブログ
[Progateブログ | HTML & CSS 環境構築](http://prog-8.com/blogs/html-environment)

#### ブログ補足
すでにエディタがインストールされている人は、新たにインストールする必要はありません。

オススメのエディタ
- Sublime Text 3
- Atom（個人的にオススメ）

<br>

## 2. GitおよびGithubを用いてHTMLを公開する

### 参考ブログ
Macの方 → [Progateブログ | 【Mac】Gitの環境構築](http://prog-8.com/blogs/git-preparation-mac)\
Windowsの方 → [Progateブログ | 【Windows】Gitの環境構築](http://prog-8.com/blogs/git-preparation-windows)

#### ブログ補足
上記ブログの「Githubの設定」という部分までやってください。\
（「Githubにプッシュする」より先はやらなくて大丈夫です。）

### リモートにプッシュする
「Githubの設定」までが完了したら、先ほど作成したHTMLファイルをGithub上にプッシュしてみましょう。

ターミナルで先ほど作成した「html_lesson」というフォルダに移動します。
```
$ cd ~/Desktop/html_lesson
```

「html_lesson」ディレクトリ以下をGitの管理下に置き、リモートを登録
```
$ git init
$ git remote add origin URL
```

変更をAddしてCommitしてPush！
```
$ git add .
$ git commit -m "initial commit"
$ git push origin master
```

### プッシュしたページを公開する
1. リポジトリページの「Settings」をクリック
2. 「Github Pages」の項目で、「Source」を「master branch」に変更して保存
3. しばらく待ってから、`アカウント名.github.io/リポジトリ名` にアクセス

<br>

**これで、自分でHTMLファイルを作成し、公開するところまでが完了しました！！**

<br>

## 3. ページをカスタマイズする
- リポジトリ名を「アカウント名.github.io」とすると、URLは `アカウント名.github.io` だけになります。

参考リンク集\
[https://paper.dropbox.com/doc/sundayschool-9U9Ds9Vd4BjHiMI01bUPK](https://paper.dropbox.com/doc/sundayschool-9U9Ds9Vd4BjHiMI01bUPK)

要素の検証ブログ\
[http://prog-8.com/blogs/inspect-element](http://prog-8.com/blogs/inspect-element)