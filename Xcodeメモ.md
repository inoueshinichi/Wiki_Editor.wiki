### 参考


### 環境変数を確認する方法
1. ターミナルでXcodeのプロジェクト(.xcodeproj)のあるディレクトリに移動
2. `xcodebuild -showBuildSettings` を叩く


### AppleClangの実行ファイルのパス
`/Applications/Xcode.app/contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/clang++`

### SDKのパス
`/Application/Xcode.app/contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX13.1.sdk`
+ SDKのバージョンは変わる

### プロジェクトファイルがあるディレクトリのパス変数
+ $(SRCROOT)

### デフォルト設定でコンパイルした実行ファイルが保存される場所
``
