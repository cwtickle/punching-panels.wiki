# 個人用リポジトリの作成方法
- 本リポジトリはテンプレートリポジトリに設定しています。  
GitHubアカウントを持っている方であれば、テンプレートリポジトリを使って個人用リポジトリを作成することで個人作品の管理をGitHubで行うことが可能です。

## 作成・設定方法
- 最新の情報は下記GitHub Docsをご覧ください。  
https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template

### 1. [本リポジトリのページ](https://github.com/cwtickle/punching-panels)より「Use this template」を選択

<img src="https://user-images.githubusercontent.com/44026291/153744217-9c0dab10-73cb-414e-ae84-992d7337eea3.png" width="80%">


### 2. 作成するリポジトリの設定

|設定項目|設定内容|
|----|----|
|Repository Name|任意の名前を指定します。|
|Description|リポジトリの説明文。設定は任意ですが、自分で判別がつく程度の内容は入れておくといいと思います。|
|Public/Private|リポジトリの公開有無を設定します。<br>個人作品用として管理する場合、「Private」推奨です。<br>リポジトリを他の人と共有する場合、「Public」を選びます。|
|include all branches|コピー元リポジトリのブランチをコピーするかどうか。<br>Forkと異なり、テンプレートからリポジトリを作成する場合はコピー元リポジトリと同期することができないので、通常チェック不要です。|

<img src="https://user-images.githubusercontent.com/44026291/153744282-24a10439-2a33-4b4a-af89-826287df1fcd.png" width="80%">

### 3. 不要ファイルの削除、整理
- コピー元リポジトリは公開用の設定になっているため、不要なファイルがあります。
これらは削除・整理した方が良いと思います。

|ファイル名|詳細|
|----|----|
|LICENSE|リポジトリを再生成した場合、元リポジトリのものが継承されます。<br>クレジットも変わってくるはずなので、削除・更新推奨です。|
|readme.md|「Public」の場合、リポジトリ目的があやふやになるため、変更することを推奨します。|

## 参考) 本リポジトリの設定
- 本リポジトリは、[Dancing☆Onigiri (CW Edition)](https://github.com/cwtickle/danoniplus)からの生成リポジトリです。  
その際の設定内容を参考に掲載します。

- ⭐ 追加 / 🔃 更新 / ❌ 削除

|フォルダ名|ファイル名|変更|詳細|
|----|----|----|----|
|danoni|*|❌|関係のないフォルダのため、削除|
|punpane|*|⭐|Punching◇Panels用のサンプルとして追加|
|img/panels|*|⭐|Punching◇Panels用の画像一式を追加|
|img/imgbase|*|❌|関係のないフォルダのため、削除|
|img/classic|*|❌|関係のないフォルダのため、削除|
|img/classic-thin|*|❌|関係のないフォルダのため、削除|
|img/note|*|❌|関係のないフォルダのため、削除|
|js/lib|danoni_legacy_function.js|❌|古い関数をあえて使うことは無いため、削除|
|js/lib|danoni_localbinary.js|🔃|Punching◇Panels用のものに変更|
|js|danoni_custom.js<br>danoni_custom2.js<br>danoni_blank.js<br>danoni_setting.js|❌|必須では無いため、削除|
|js|pstyle.js|⭐|Punching◇Panels用のカスタムJsとして追加|
|css|pstyle.css|⭐|Punching◇Panels用のカスタムCssとして追加|
|skin|danoni_skin_\*.js<br>danoni_skin_\*.css|❌|デフォルトスキン以外は必須では無いため、削除|
|-|CONTRIBUTORS.md|❌|生成後のリポジトリには無関係のため、削除|
|-|LICENSE|🔃|Punching◇Panelsの作成年に変更|
|-|readme.md|🔃|Punching◇Panels用に内容を書き換え|
|-|SECURITY.md|❌|生成後のリポジトリには無関係のため、削除|
