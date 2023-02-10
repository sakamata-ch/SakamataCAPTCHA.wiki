　本記事ではSakamata CAPTCHAをサイトに埋め込む方法について解説します。
サイトに埋め込む際には下記の法的留意点にて定める要件を満たしている必要があります。

## 法的留意点

下記の項目については順守してください (MUST):
- Sakamata CAPTCHAを埋め込むことができるサイトは、
  [ホロライブプロダクション](https://www.hololive.tv/)関係のコンテンツを提供するサイト（二次創作含む）に限られます。
- ホストするサイトで[ホロライブプロダクション 二次創作ガイドライン](https://www.hololive.tv/terms)に該当する禁止行為を行わないでください。
- 実際の日本国および所在地域の法令に適合するサイトでのみ利用できます。
- 利用したSakamataFontのリリースページに記述されている元データ一覧を必ずリンクなどで記載してください。
- SakamataCAPTCHAの画像が存在するページに次の文章を記述してください:
  `このCAPTCHAは沙花叉クロヱの手書き文字で構成されており、ホロライブ二次創作ガイドラインに順守する形で利用しています。`

## 本アプリケーションについて

　このアプリケーションはmkaraki個人が開発し、ソースコードは無償で提供されます。
このアプリケーションに一切の保証はありません。
このアプリケーションを利用することによる一切の問題について、
作者であるmkarakiは一切の責任を負いません。

　本サービスは正式なCAPTCHAアプリケーションではなく、
セキュリティ用途で実装するCAPTCHAとしての要件は一切満たしていません。

### サンプルサーバについて

　`try.captcha.sakamata.ch`はmkarakiが独自に提供するサンプルサーバです。
日本国法で認められた操作を常識の範囲内で行うことができます。
このサーバを使ったことによる問題に関して、
提供者であるmkarakiは一切の責任を負いません。

## 画像を埋め込む

　[Form](https://developer.mozilla.org/ja/docs/Web/HTML/Element/form)に内部に[img](https://developer.mozilla.org/ja/docs/Web/HTML/Element/img)を入れ、
idを`scc`に設定してください。
また、CAPTCHAを入力する`input`も作成してください。

```html
<form action="/post" method="post">
    <div>
        <img id="scc">
    </div>
    <div>
        <label for="captchainput">文字を入力</label>
        <input type="text" id="captchainput" name="input" required>
    </div>
</form>
```

　下記のJavaScriptソースを読み込んでください。
また、必要に応じて1行目のJSファイルのパスと、3行目の第2引数にあるエンドポイントURLを変更してください。
例えばサンプルサーバを利用する際は、`https://try.captcha.sakamata.ch`を先頭に付けてください。

```html
<script src="/assets/v1/scaptcha.js"></script>
<script>
    registerSakamataCaptcha('scc', '/');
</script>
```

　Postをする際に`scaptchasd`が追加されます。次章で`seed`として扱ってください。

## 認証する

　エンドポイントの`/api/v1/check.php`に`seed`と`input`を設定し、POSTしてください。
JSONで認証結果が返されます。

```json
{
    "ok": true
}
```