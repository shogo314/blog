## 解法記事

- AtCoder の解法記事には、frontmatter の `difficulty` に AtCoder Problems の表示上の難易度を必ず記入する。公開前に未記入がないことを確認する。
- 難易度は `~/procon-statements/atcoder/list/` の `problem-models.json` をまず確認し、対象がなければ最新版を取得して同じ場所に保存する。API の値が 400 未満なら `Math.round(400 * Math.exp((difficulty - 400) / 400))` に変換し、400 以上ならそのまま使う。
- 難易度がまだ提供されていない場合は推測で埋めず、未提供であることをユーザーに伝える。

## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Documentation

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)
