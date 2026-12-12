{
  "name": "multilingual-translator-app",
  "version": "1.0.0",
  "description": "日本語から英語・タガログ語・ポルトガル語へ一括翻訳するネイティブアプリ",
  "main": "www/index.html",
  "scripts": {
    "sync": "npx cap sync",
    "android": "npx cap open android",
    "ios": "npx cap open ios"
  },
  "dependencies": {
    "@capacitor/android": "^6.1.2",
    "@capacitor/core": "^6.1.2",
    "@capacitor/ios": "^6.1.2"
  },
  "devDependencies": {
    "@capacitor/cli": "^6.1.2"
  }
}