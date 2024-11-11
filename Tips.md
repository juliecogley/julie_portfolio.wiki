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

### Top画像リンクなし
画像をリンクしたくない場合、Showcaseの .vto ファイルのFrontmatterを編集：



Hide link
Private
