Site operations は次の通り：

Site folder and file structure has meaning. Lume works based on the deno.json and _config.ts files. 

The _config.ts pulls in lume, lume cms, plugins, and runs scripts such as the one to zip the files, or pull holiday data. 

Lume has various plugins that perform tasks that you would otherwise do manually. 

* feed - makes an rss feed
* sitemap - makes a sitemap.xml
* lightningcss - optimizes your css, so it works with more browsers
* metas - adds title, description, og etc to head
* picture / transform images - allows you to automatically make src-set variants from a single image
* brotli - compresses html and css using brotli, so you have index.html and index.html.br.
* phosphor - allows easy to use icons 

When you generate the site it is built into _site, and the above plugins create various files and take various actions.

Log into your Deno Deploy account with your Github credentials. https://deno.com/deploy
You can see the projects that are linked to your git repo. 
The serve.ts file is the "entry point" for Deno Deploy, in other words, what it uses to act as a file server. 
All you have to do is git push to main, and Deno Deploy will pick that up and publish. 




