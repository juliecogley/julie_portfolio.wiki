### Site operations は次の通り：

Siteのフォルダーとファイル構成は意味ある。基本、Lumeは`deno.json`と`_config.ts`ファイルで起動しています。

まず、`deno.json`は、Denoに関する設定（Lume / Lume CMSのバージョンどれを使うか）とDeno のタスク定義（いわゆるマクロ）が入っています。また、`_config.ts`は色んなソフトを引っ張ってきて（Lume、Lume CMSやPluginなど）、ビルド前後で実行するスクリップトも定義する（サイトファイルのZIP、何らかのデータをＡＰＩから引っ張ってくる）。

Lumeプラグインにて、普段面倒な手作業を自動にしてくれる。例えば：

* feed - RSSフィードを立てる
* sitemap - sitemap.xml組み込んでくれる
* lightningcss - より多くのブラウザーで動作出来るようCSSオプティマイズしてくれる
* metas - `<head>`に title, description, og など足してくれる
* picture / transform images - 一つの画像からsrc-setバリアントを作ってくれる
* brotli - html や css を圧縮して、結果 index.html も index.html.brがサイトファイルに出来る
* phosphor - 使い安いアイコンを用意してくれる （/about/に使ってみた）

サイトビルドする時、上記プラグインを使ってLumeが`_site`書き込みます。

Deno Deploy <https://deno.com/deploy> にホスティングしています。ログインするのに、Githubユーザーとパスを使います。
ログイン後、プロジェクトの一覧があり、Gitのリポに結びついていることが解ります。
プロジェクトルートにある、`serve.ts`が、ウェブサーバーとして、Deployが使ってくれる。Deployのプロジェクトを作る時、Entry Pointを、そのファイルに指定すると、動作してくれる。
公開は、mainブランチにプッシュするのみ。GitHubがそこでアクションを実行して、Deno Deployに渡す。Deployが、そこからアップしてくれる。

Vento templates let you do things like "if" or "for". You can loop through pages, so that you can create, say, a `<li>` for each, making a list of blog pages. In the case of this site, we use that to make the array of images on the top page. For example, you can see `{{ for ...` or `{{ if ...` here: 

```
{{ for item of search.pages(`type=showcase`, "order=asc") }}
<div class="fl w-100 w-50-m w-25-l pv3 pa3-m pa4-l">
  {{ if !item.hidelink }}<a href="{{ item.url }}" target="_blank">{{ /if }}
    <div class="aspect-ratio aspect-ratio--3x4 shadow-1 br1">
      <span style="background-image:url({{ item.indeximage }});" class="dt cover bg-center aspect-ratio--object grow-large hide-child br1">
        <span class="white dtc v-mid w-100 h-100 child bg-black-40 pa5 br1"><em><span class="bg-white-40">{{ item.category }}
        {{if item.url.includes("/private/")}}
        <span class="dark-red">&nbsp;{{ "lock-laminated" |> phosphor("duotone") }}{{ "password" |> phosphor("duotone") }}</span>
        {{/if}}
        </span><br>{{ item.indextitle }}</em></span>
      </span>
    </div>
  {{ if !item.hidelink }}</a>{{ /if }}
</div>
{{ /for }}
```

How the site gets built is: 

1. You make edits, and do git commit / git push as usual, to main branch. 
2. The github action deploy.yml runs, when it detects a push to main, then clones the repo, builds it, and deploys it to the named deno deploy project. 
3. Deno Deploy receives the files, and serve.ts is set as the entrypoint, so it serves that. 
4. People access the domain that is linked in the project, and Deno Deploy executes serve.ts, and the visitor sees the site. 

