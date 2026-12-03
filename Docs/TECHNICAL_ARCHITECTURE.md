# Manyou 技术架构

## 1. 总体结构

采用分层、模块化架构。依赖方向由 UI 指向 Domain，再由 Data / Infrastructure 实现 Domain 所需能力。SourceEngine 不依赖 SwiftUI，Reader 不依赖具体来源。

```text
SwiftUI Features
      |
 ViewModels / UseCases
      |
    Domain
  /    |     \
Data SourceEngine Reader Core
  \    |     /
 Infrastructure
(URLSession / SwiftData / FileManager / Image Cache)
```

## 2. 建议目录

```text
Manyou/
├── App/
│   ├── ManyouApp.swift
│   ├── AppRootView.swift
│   └── AppDependencies.swift
├── Domain/
│   ├── Models/
│   ├── Repositories/
│   ├── UseCases/
│   └── Errors/
├── Features/
│   ├── Discover/
│   ├── Library/
│   ├── Sources/
│   ├── MangaDetail/
│   ├── Reader/
│   ├── Downloads/
│   └── Profile/
├── SourceEngine/
│   ├── Protocols/
│   ├── Adapters/
│   ├── Configuration/
│   ├── Validation/
│   └── Parsing/
├── Data/
│   ├── SwiftData/
│   ├── Repositories/
│   └── Mappers/
├── Infrastructure/
│   ├── Networking/
│   ├── ImageLoading/
│   ├── Caching/
│   ├── Downloads/
│   └── FileStorage/
├── Shared/
│   ├── Components/
│   ├── Extensions/
│   └── Utilities/
└── Resources/
```

## 3. 关键模块职责

### App
创建依赖容器、SwiftData ModelContainer、根导航和全局环境配置。

### Domain
定义纯 Swift 模型、Repository 协议、UseCase 和领域错误。尽量不依赖 SwiftUI、SwiftData 或网络框架。

### SourceEngine
负责来源配置解析、安全校验、能力探测、适配器注册和来源数据转换。禁止执行远端任意代码。

### Networking
封装 URLSession、超时、重试策略、重定向校验、请求限速和错误映射。

### Reader
管理阅读布局、阅读方向、当前页、图片状态和进度保存。阅读器只接收标准化的章节页列表。

### ImageLoading / Caching
负责图片请求、解码、内存缓存、磁盘缓存、并发控制、取消和缓存淘汰。

### Downloads
管理下载队列、任务状态、文件落盘、校验、恢复和删除。

### Data
SwiftData 持久化来源元数据、漫画元数据、收藏、阅读进度和下载索引。图片文件本体放在 App 沙盒文件目录。

## 4. 数据持久化建议

SwiftData 模型（初步）：
- `StoredSource`
- `StoredManga`
- `LibraryEntry`
- `ReadingProgress`
- `DownloadRecord`
- `ReaderPreferences`

不要将大量图片二进制数据存入 SwiftData。建议目录：

```text
Application Support/
├── Sources/
├── Downloads/
│   └── <sourceID>/<mangaID>/<chapterID>/
├── ImageCache/
└── Backups/
```

缓存与下载应分开管理：缓存可自动淘汰；下载内容由用户明确管理，不能被普通缓存清理误删。

## 5. 网络请求生命周期

1. UseCase 请求 Repository。
2. Repository 找到对应 Source Adapter。
3. Adapter 创建受限请求描述。
4. NetworkClient 校验 URL、请求头和重定向目标。
5. 响应经状态码、大小和 MIME 检查。
6. Adapter 解码并映射为 Domain Model。
7. UI 更新状态。

所有请求支持取消和超时。重试只针对可重试错误，使用有限次数和退避策略，不对 401/403 等访问拒绝错误无限重试。

## 6. 图片加载与缓存

- Reader 只请求当前页和相邻少量页面。
- 预加载并发数可配置且有硬上限。
- 图片解码放在合适的后台执行路径。
- 限制最大像素尺寸和文件大小，防止内存耗尽。
- 使用内存缓存 + 磁盘缓存；下载章节单独存储。
- 支持请求取消、失败重试、缓存命中和缓存清理。
- 图片视图应有 loading / loaded / failed / offline-missing 状态。

## 7. 下载管理

下载记录包含来源、漫画、章节、目标路径、状态、总页数、已完成页数、错误信息和更新时间。

下载任务应：
- 限制并发和总量。
- 支持取消；暂停能力可按实现阶段加入。
- 每张图片下载后校验响应和可解码性。
- 采用临时文件写入后原子移动，避免留下损坏文件。
- 应用重启后可恢复队列状态。
- 只有全部必要页面完成并通过校验后，章节才标记为可离线阅读。

## 8. 测试与构建

- Domain：纯单元测试。
- SourceEngine：配置解析、安全校验、字段映射 fixture 测试。
- Networking：Mock URLProtocol 测试状态码、超时、重定向和响应限制。
- Reader：阅读方向、模式布局和进度恢复测试。
- Downloads：中断、失败、重试、重复下载和文件完整性测试。
- UI：添加来源、搜索、打开章节、离线阅读的关键路径测试。

云构建环境必须配置匹配的 Xcode 版本、iOS SDK、签名方式和 Bundle ID。模拟器构建与真机签名构建应区分；不要把未签名构建称为可直接安装的 IPA。
