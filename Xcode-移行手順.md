# Xcode11 への移行

### Xcode11 のインストール
App Store から Xcode11 にアップデートします。  
または直接[ダウンロード](https://developer.apple.com/download/more/)してインストールすることもできます。  

ターミナルから Swift のバージョンが 5.1 になっていることを確認してください。  

```
$ swift -version
Apple Swift version 5.1 (swiftlang-1100.0.270.13 clang-1100.0.33.7)
Target: x86_64-apple-darwin18.7.0
```

### Xcode11 対応ブランチのチェックアウト

~`otonari-iOS` プロジェクトの `feature/xcode11-ios13` ブランチをチェックアウトしてください。~  
↑ master にマージ済みです。  

### Gem ライブラリのアップデート  

```
bundle install
```

### CocoaPods ライブラリのアップデート  

```
bundle exec pod repo update
bundle exec pod install
```

### Carthage ライブラリのアップデート  

```
carthage bootstrap --platform iOS --no-use-binaries --new-resolver
```

# Xcode12 への移行

https://github.com/Carthage/Carthage/issues/3019  
2020年9月時点では、上記問題により Cartahge のビルドに失敗します。  
ワークアラウンド用のシェルを用意したのでこちらを実行することでビルドできます。  

```
$ sh ./carthage-build.sh --platform iOS --no-use-binaries --cache-builds
```