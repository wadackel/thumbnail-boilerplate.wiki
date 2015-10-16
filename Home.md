
設定ファイルと簡単なテンプレートから、静的なファイルを生成します。



## 使い方


### 必須環境
Windows, OS Xのどちらの場合でも、[Node.js](https://nodejs.org/en/)をインストールする必要があります。

> インストーラをDL  
> [https://nodejs.org/en/](https://nodejs.org/en/)


### インストール

#### GUI

[リポジトリ](https://github.com/tsuyoshiwada/thumbnail-boilerplate)からZipファイルをダウンロード・展開した後、ターミナル(コマンドプロンプト)で展開したディレクトリへ移動します。

そこで、`npm`の必要なモジュールをインストールしてください。

```
$ npm install
```


#### CLI

```
$ git clone https://github.com/tsuyoshiwada/thumbnail-boilerplate.git
$ cd thumbnail-boilerplate
$ npm install
```



## 画像の生成
まずはじめに、`ps-actions`ディレクトリにあるPhotoShop用のアクションファイル`w300.atn`を実行・登録します。  

> **NOTE**  
> 既に登録している場合は不要です。

使用する画像を`assets/images`へ全て入れます。  
PhotoShopを開いて、`ファイル -> スクリプト -> イメージプロセッサー`を開きます。  
ウィンドウが開いたら下記の設定に従って進めていき、最後に実行ボタンを選択します。

* **処理する画像を選択:** フォルダを選択で`assets/images`を選択
* **処理後の画像を保存する場所を選択:** 同じ場所に保存を選択
* **ファイル形式:** JPEGとして保存(画質は`1~12`で任意の値)
* **環境設定:** アクションを実行にチェックして、`w300->XX_to_w300`を選択

`assets/images/JPEG`ディレクトリが生成されたら、`thumbnails`など任意のディレクトリ名に変更しておきます。




## 各コマンド

### HTMLの生成
```
$ npm run build
```

`dist`ディレクトリが生成されます。中には、HTML, CSSなどのファイルが含まれます。  
最終的に必要なファイルはこのファイルのみです。



### 作業開始
```
$ npm start
```

ブラウザが自動で立ち上がり、生成されたHTMLが表示されます。  
設定ファイルやテンプレートなどに変更を加えると、ブラウザが自動更新されます。




## カスタマイズ

### 設定ファイルの編集
`config.coffee`を開いて、下記の項目を編集します。

* **title:** `title`タグに入るタイトル
* **blocks:** 各ブロック。ここは配列となっていて、数を増やした分だけブロックが増えます。
