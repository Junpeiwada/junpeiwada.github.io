# junpeiwada.github.io

https://junpeiwada.com/ のトップに出す入口ページ。GitHub Pages のユーザーサイトとして `main` の直下を公開する。

- `index.html`: 入口ページ（依存なしの HTML 1 枚。上部の等高線は canvas で描く）
- `404.html`: 旧ブログ BitBlt（2008〜2025、WordPress.com）の古い URL を `junpeiwadadotcom.wordpress.com` の同じパスへ転送する。プロジェクトサイト（`/blog/` など）の下で見つからない URL は転送しない
- `robots.txt` / `sitemap.xml`: 入口ページと各サイトのサイトマップの場所
- `og.png`: SNS で共有したときの画像（1200×630）

このリポジトリには、プロジェクトサイトと同じ名前のフォルダ（`blog/`・`JProducts/`・`AISandbox/` など）を置かない。置くとパスがぶつかる。
