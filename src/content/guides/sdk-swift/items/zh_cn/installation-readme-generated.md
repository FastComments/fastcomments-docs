### Swift Package Manager

将以下内容添加到您的 `Package.swift` 文件中：

```swift
dependencies: [
    .package(url: "https://github.com/fastcomments/fastcomments-swift.git", from: "4.0.0")
]
```

或者在 Xcode 中：
1. File > Add Packages...
2. 输入仓库 URL：`https://github.com/fastcomments/fastcomments-swift.git`
3. 选择您想使用的版本

### 系统要求

- Swift 5.9+
- iOS 13.0+ / macOS 10.15+ / tvOS 13.0+ / watchOS 6.0+