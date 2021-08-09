##  学習中にこまったこと

### ESMで書かれたライブラリをNextで使うと[ERR_REQUIRE_ESM]で落ちる

【対応日】
* 2021/08/08

【対象パッケージ】
* [remark](https://www.npmjs.com/package/remark)
* remark-html

v14からESMのみに・・

【対処方法】  
バージョン指定でインストール (v13)  
※公式のテンプレートは、v12だが・・npm 脆弱性がでたので v13でインストール
