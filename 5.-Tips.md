### Localで閲覧する

CLIでプロジェクトフォルダーに入って、
`> deno task lume --serve` を打ってから、<http://localhost:3000> を開く。
編集してから直ぐその変更が見れます

### Siteをビルドする
ビルドだけでしたら：
`> deno task lume`

### Commandを確認する
プロジェクトルートにある、`deno.json`にあるのでそれ開いて確認する

### Site 公開

```
git commit  
git push
```

Mainにプッシュするだけで、公開。

### ホスティングを確認する
Deno Deploy使って無料アカウントで公開していますので、Githubにログインしてから、Deno Deploy <https://deno.com/deploy> でログインするとGithub撰ぶ形でログインする。

### Lume アップグレードする
Changelog <https://github.com/lumeland/lume/blob/main/CHANGELOG.md> を確認してから、

`> deno task lume upgrade`

時々、Breaking Changeがあるので、あるかどうか、確認してからの方が、リスク少ない。

### Site `<head>` 編集したい

`src/_includes/layouts/base.vto`

プラグインにて自動注入のものもある、例えば metaプラグインからogタグなど。

### Site トップやアバウト 編集したい

`src/index.vto`  
`src/about.vto`

### Site Showcase 編集したい

`src/showcase/hogehoge.vto`  

### Top Showcase画像リンクなし
画像をリンクしたくない場合、Showcaseの .vto ファイルのFrontmatterを編集して、 `hidelink: true` にする：
  
<img width="614" alt="JRC-Screenshot 2024-11-11 at 11 48 28" src="https://github.com/user-attachments/assets/ab409bc6-c963-4264-8a60-7d521524ac23">
  
### Showcaseパスワード保護設定、保護解除
  
Showcaseにパスワードかけたい場合、url に `/private/` を入れる。逆のパターンもありえます、保護していたが、今はオープンにしたい場合、`/private/` を取り除くだけ。例えば `/showcase/private/hogehoge` を、`/showcase/hogehoge` に編集して保存するだけでＯＫ。
  
<img width="614" alt="JRC-Screenshot 2024-11-11 at 11 51 32" src="https://github.com/user-attachments/assets/1ae72b51-d3dc-4d1e-9c56-38f6e7f4bcbf">  
  
フォルダーは関係無く、urlを編集すれだけで、ＯＫです。プロジェクトルートにある`serve.ts`が、確認してくれます。
  
<img width="614" alt="JRC-Screenshot 2024-11-11 at 11 54 17" src="https://github.com/user-attachments/assets/55564adc-1184-482a-be82-a9a897f17504">  

### プライベート Showcase パスワード変更

パスワードを変更したい場合、Deno Deployの関数を変更するとできる。Deno Deployのプロジェクト開いて、Settings撰んで、Environment Variablesセクションの `USER_1_PASS` 変数を変更する。