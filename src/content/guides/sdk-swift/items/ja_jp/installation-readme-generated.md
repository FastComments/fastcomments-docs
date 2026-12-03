### Swift Package Manager

`Package.swift` ファイルに以下を追加します:

```swift
dependencies: [
    .package(url: "https://github.com/fastcomments/fastcomments-swift.git", from: "4.0.0")
]
```

または Xcode の場合:
1. File > Add Packages... を選択
2. リポジトリ URL を入力: `https://github.com/fastcomments/fastcomments-swift.git`
3. 使用するバージョンを選択

### 要件

- Swift 5.9+
- iOS 13.0+ / macOS 10.15+ / tvOS 13.0+ / watchOS 6.0+