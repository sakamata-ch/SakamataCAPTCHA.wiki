　`scaptcha.js`はSakamataCAPTCHAをFormに実装するコードが含まれたJavaScriptコードです。

　`scaptcha.js`は`/assets/v1`の下に存在します。
このコードに破壊的変更があった場合、
バージョンを表す数値がインクリメントされます。
本Wikiでは各バージョンをセクションに分け記述します。

## v1

### registerSakamataCaptcha

　`registerSakamataCaptcha`を実行すると、指定されたimg要素に適正なCAPTCHAイメージを設定し、
img要素の親要素にseedが設定されたhidden inputを追加します。

```js
registerSakamataCaptcha(elementId, endpoint, formNameS = 'scaptchasd', seed = null)
```

引数:
- elementId: CAPTCHAを表示するimg要素のidを指定します (required)
- endpoint: SakamataCAPTCHAのサーバを指定します (required)
  - 例: `https://captcha.example.com/`, `/`
- formNameS: Formで送信されるseedの名前を指定します (default: `scaptchasd`)
- seed: 画像生成シードを設定します。指定されていない場合、ランダムに生成します。
