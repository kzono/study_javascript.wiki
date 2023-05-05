
- [2000年以降20年間のプログラミング技術の歴史を振り返って、得た知見を書いてみる](https://qiita.com/k5n/items/0fbd47bb2ba0625c37ce)
- [2000年から2010年、2020年ぐらいのWeb開発変遷](https://zenn.dev/laiso/scraps/4c029adf7b4f51)
- [Jamstackが注目される理由をWeb開発の歴史や背景から解説！](https://blog.gini.co.jp/jamstack-hisory/)
- [Webサイト表示の流れをざっくりとまとめた。HTML,CSSからSPA,SSR,SSGまで。](https://tadtadya.com/summary-of-the-web-site-display-process-flow/)
- [サーバーサイドレンダリング（SSR）が必要な理由まとめ！](https://www.ragate.co.jp/blog/articles/10524)
- [Webアプリケーション技術スタック比較](https://eldorado-of.info/wiki/research/web%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E6%8A%80%E8%A1%93%E3%82%B9%E3%82%BF%E3%83%83%E3%82%AF%E6%AF%94%E8%BC%83)

# SSG,SSR,CSR(SPA)使い分けの指針
以下の記事が詳しくてわかりやすかった。
- [SPA, SSG, SSRはどんなアプリケーションに向いている？ （前編）](https://note.com/funteractive_inc/n/n3c7275b11b8d)
- [SPA, SSG, SSRはどんなアプリケーションに向いている？ （後編）](https://github.com/kzono/study_javascript/wiki/Web-Application-History/_edit)

## 選定のガイドライン
- ユーザごとに別の内容を表示する必要があるか？すべてのユーザに同じ内容を提供すれば良いのか？
- 編集してから即時に表示する必要があるのか？
- SEO が重要か？それともユーザごとの内容であり、SEOの対象外か？

全てのユーザに同じ内容でよく、リアルタイム性も求めないのならば、SSGが良い。事前にHTMLを作成済であるため、表示は早い。静的コンテンツの置き場所だけで良い（AWS S3 など）ので、SSRより安価である。（SSRの場合は動的にHTMLをサーバ側で作成する必要があるため、サーバが必須）

SSGだと、記事の追加の際、サイト全体のビルド（HTMLの再生成）となるため、ビルドに時間がかかる。その対策として、ISR(Incremental Static Regeneration)がある。

管理画面のように、ログインして使用するサービスはユーザごとに表示内容が異なり、SEOの対象外。この場合はSPA(CSR)が良い。

- [SSR/SSG/ISRって何？？ AWSでホストする方法](https://zenn.dev/yoshii0110/articles/4737035121796b)

SSR は設計で検討することが多い。ユーザ共通で良い部分とユーザごとに表示を変える部分をしっかり分析する必要がある。共通部分はできればSSGしておくと実行時のサーバ側の負荷が軽くなり、表示速度も早くなる（クライアントサイドのブラウザ側での再描画だけで住むため）。

# SSG Frameworks
- [Site Generators](https://jamstack.org/generators/)