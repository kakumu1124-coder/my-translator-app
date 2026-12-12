name: Build Android APK

on:
  push:
    branches: [ main, master ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: リポジトリのチェックアウト
        uses: actions/checkout@v4

      - name: Node.js のセットアップ
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Java (JDK 17) のセットアップ
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: 依存パッケージのインストールとAndroidプロジェクト生成
        run: |
          npm install
          npx cap add android
          npx cap sync android

      - name: Android権限（マイク・インターネット）の自動追加
        run: |
          MANIFEST="android/app/src/main/AndroidManifest.xml"
          sed -i 's/<uses-permission android:name="android.permission.INTERNET" \/>/<uses-permission android:name="android.permission.INTERNET" \/>\n    <uses-permission android:name="android.permission.RECORD_AUDIO" \/>\n    <uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" \/>/' $MANIFEST

      - name: APKファイルのビルド実行
        run: |
          cd android
          chmod +x gradlew
          ./gradlew assembleDebug

      - name: 完成したAPKのアップロード
        uses: actions/upload-artifact@v4
        with:
          name: 3言語一括翻訳アプリ-APK
          path: android/app/build/outputs/apk/debug/app-debug.apk