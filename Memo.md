##  学習中にこまったこと

### ESMで書かれたライブラリを使うと[ERR_REQUIRE_ESM]でNextが落ちる

remark が `v14`から`ESMのみ`に・・

【対象パッケージ】
* [remark](https://www.npmjs.com/package/remark)
* remark-html

【対処方法】  
バージョン指定でインストール (v13)  

```
npm i remark@13 remark-html@13
```

【備考】
公式のテンプレートは、v12だが・・npmパッケージの脆弱性がでたので v13でインストール
