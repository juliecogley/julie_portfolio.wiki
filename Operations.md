### Site operations は次の通り：

Siteのフォルダーとファイル構成は意味ある。基本、Lumeは`deno.json`と`_config.ts`ファイルで起動しています。

まず、`deno.json`は、Denoに関する設定（Lume / Lume CMSのバージョンどれを使うか）とDeno のタスク定義（いわゆるマクロ）が入っています。また、`_config.ts`は色んなソフトを引っ張ってきて（Lume、Lume CMSやPluginなど）、ビルド前後で実行するスクリップトも定義する（サイトファイルのZIP、何らかのデータをＡＰＩから引っ張ってくる）。


The _config.ts pulls in lume, lume cms, plugins, and runs scripts such as the one to zip the files, or pull holiday data. 

Lume has various plugins that perform tasks that you would otherwise do manually. 

* feed - makes an rss feed
* sitemap - makes a sitemap.xml
* lightningcss - optimizes your css, so it works with more browsers
* metas - adds title, description, og etc to head
* picture / transform images - allows you to automatically make src-set variants from a single image
* brotli - compresses html and css using brotli, so you have index.html and index.html.br.
* phosphor - allows easy to use icons, and you can see some on /about/.

When you generate the site it is built into _site, and the above plugins create various files and take various actions.

Log into your Deno Deploy account with your Github credentials. https://deno.com/deploy
You can see the projects that are linked to your git repo. 
The serve.ts file is the "entry point" for Deno Deploy, in other words, what it uses to act as a file server. 
All you have to do is git push to main, and Deno Deploy will pick that up and publish. 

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

