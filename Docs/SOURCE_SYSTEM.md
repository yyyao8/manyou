# Manyou 漫画源系统规范

## 1. 设计目标

来源系统负责把不同来源的数据适配为统一 Domain Models。UI 和 Reader 不应知道数据来自哪个网站，也不应直接解析 HTML 或拼接来源 URL。

核心原则：
- 先支持稳定、可测试的 JSON/API 来源。
- 允许用户通过 URL 添加来源，也允许导入 JSON 配置文件。
- 所有来源使用统一协议和能力声明。
- 配置采用声明式规则，不执行远端脚本。
- 来源访问必须遵守授权、网站条款和技术访问限制。

## 2. 来源类型与阶段

### V1：受支持的 JSON API 来源
来源配置描述 API 基础地址、端点、HTTP 方法、查询参数映射、响应 JSON 路径和字段映射。解析逻辑由应用内实现。

### V1：URL 探测
用户输入 URL 后，应用只进行安全校验和有限探测：
- 判断是否为受支持的 Manyou 源清单格式；
- 或识别为用户已知的受支持 API 根地址；
- 不对任意网页进行无限爬取；
- 无法识别时提示需要导入配置文件或使用受支持的适配器。

### V2：受限 HTML 规则适配
仅支持明确允许自动化访问的网页。选择器规则必须是声明式配置；不支持 JS 执行、验证码绕过、登录绕过或付费墙访问。

### 不支持
- 任意 JavaScript / Lua / Python 等远端脚本。
- 动态加载二进制插件。
- 绕过 DRM、登录、付费、验证码、访问控制或反爬机制。

## 3. 统一能力协议

建议定义 `MangaSource` 协议，能力可选：
- `supportsHome`
- `supportsSearch`
- `supportsCategories`
- `supportsLatest`
- `supportsPopular`
- `supportsMangaDetail`
- `supportsChapters`
- `supportsPageImages`
- `supportsPagination`

调用方先检查能力，再展示对应 UI。来源不支持的能力不能返回伪造数据。

概念接口示意（实际签名由实现阶段调整）：

```swift
protocol MangaSource {
    var descriptor: SourceDescriptor { get }

    func fetchHome(page: Int) async throws -> PageResult<MangaSummary>
    func search(keyword: String, page: Int) async throws -> PageResult<MangaSummary>
    func fetchDetail(id: String) async throws -> MangaDetail
    func fetchChapters(mangaID: String) async throws -> [Chapter]
    func fetchPages(chapterID: String) async throws -> [MangaPage]
}
```

## 4. 标准数据模型

建议模型至少包含：

- `SourceDescriptor`：来源 ID、名称、版本、基础 URL、能力、状态。
- `MangaSummary`：稳定 ID、来源 ID、标题、封面 URL、作者（可选）、标签（可选）。
- `MangaDetail`：摘要字段、简介、作者、状态、标签。
- `Chapter`：稳定 ID、漫画 ID、标题、章节序号（可选）、发布时间（可选）。
- `MangaPage`：页序号、图片 URL、可选宽高。
- `PageResult<T>`：数据项、当前页、是否有下一页。
- `SourceError`：配置无效、网络错误、HTTP 错误、解析错误、能力不支持、内容不可用、访问被拒绝。

所有 ID 应在来源范围内稳定；持久化主键建议组合 `sourceID + remoteID`，避免不同来源 ID 冲突。

## 5. JSON 源配置建议格式

以下为产品内部规范草案，不代表任何真实第三方来源：

```json
{
  "schemaVersion": 1,
  "id": "example.reader",
  "name": "Example Authorized Source",
  "baseURL": "https://example.org/api/",
  "adapter": "rest-json-v1",
  "capabilities": ["search", "detail", "chapters", "pages"],
  "endpoints": {
    "search": {
      "path": "manga",
      "method": "GET",
      "query": {
        "keyword": "$keyword",
        "page": "$page"
      },
      "response": {
        "itemsPath": "data.items",
        "hasNextPath": "data.hasMore"
      },
      "fields": {
        "id": "id",
        "title": "title",
        "coverURL": "cover"
      }
    }
  }
}
```

配置规范：
- 仅接受 `schemaVersion` 支持的版本。
- URL 必须通过安全校验。
- 端点 path 必须相对 baseURL，禁止任意 scheme。
- 只允许白名单 HTTP 方法（首版优先 GET）。
- `$keyword`、`$page` 等变量只能来自已定义参数，不允许表达式求值。
- JSONPath/JMESPath 如需使用，必须选定受限且经过测试的实现；首版也可先支持简单点路径。
- 禁止在配置中存储明文密码、Cookie、Bearer Token。若未来支持用户授权凭据，必须使用 Keychain，并在导出时排除。
- 配置大小、字段数量、字符串长度和嵌套深度均需限制。

## 6. URL 与网络安全

- 默认只允许 HTTPS。
- 拒绝 `file:`, `data:`, `javascript:`, `ftp:` 等 scheme。
- 拒绝 localhost、回环、链路本地、私有地址及云元数据地址，防止 SSRF。
- 对 DNS 解析结果和每次重定向目标重新校验；不能只检查用户输入的原始 URL。
- 限制重定向次数、连接/读取超时和响应体大小。
- 不允许任意请求头覆盖系统安全相关字段。
- 不记录 Authorization、Cookie、签名参数和敏感查询参数。
- 图片 URL 也必须执行相同安全校验。

## 7. 图片请求与鉴权

部分来源可能要求图片请求使用与 API 相同的 Referer 或用户授权的请求头。设计 `RequestPolicy`，由来源适配器提供受限、明确的请求策略。

- 不硬编码第三方账号或令牌。
- 不伪造身份或绕过访问控制。
- 用户提供的凭据应安全存储于 Keychain。
- 图片加载失败要区分 403、404、超时、解码失败和离线缺失。
- 对每个来源设置并发上限和速率限制。

## 8. 测试策略

- 使用本地 Mock URLProtocol 或本地测试服务，不依赖真实第三方站点。
- 覆盖有效配置、缺字段、未知 schemaVersion、非法 URL、重定向到私有地址、超大响应、错误 JSON 路径和能力不支持。
- 为每个适配器准备固定 fixture。
- 不将未经许可的真实漫画内容或第三方源配置提交到仓库。
