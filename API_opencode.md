# Z-Library RESTful API 逆向分析文档

> 本文档由 opencode AI 助手基于 Python 源码逆向分析生成
> 目标域名：z-library.sk

## 概述

Z-Library 是一个电子书分享网站，本文档基于其异步 Python API 库逆向分析得出。

## 基础信息

| 项目 | 值 |
|------|-----|
| 主域名 | `https://z-library.sk/` |
| Tor 域名 | `http://bookszlibb74ugqojhzhg2a63w5i2atv5bqarulgczawnbmsb6s6qead.onion` |
| 登录域名 | `https://z-library.sk/rpc.php` |
| Tor 登录 | `http://loginzlib2vrak5zzpcocc3ouizykn6k5qecgj2tzlnab5wcbqhembyd.onion/rpc.php` |

## 认证方式

### Cookie 认证
登录成功后，服务端返回以下 cookies：
- `remix_userkey` - 用户认证密钥
- `remix_userid` - 用户 ID

所有需要认证的请求都需要携带这两个 cookie。
**注意**：库的实现要求登录后才能执行 `search()` / `full_text_search()`，未登录会直接抛 `NoProfileError`。
如果使用 onion 域名，登录后还会通过 `/?remix_userkey=...&remix_userid=...` 额外请求一次以刷新 cookies。

---

## API 端点

### 1. 登录

**请求方式：** `POST`

**URL：** `https://z-library.sk/rpc.php`

**请求参数（表单格式）：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| isModal | bool | 是 | 固定值 `true` |
| email | string | 是 | 登录邮箱 |
| password | string | 是 | 登录密码 |
| site_mode | string | 是 | 固定值 `books` |
| action | string | 是 | 固定值 `login` |
| isSingleLogin | int | 是 | 固定值 `1` |
| redirectUrl | string | 是 | 固定值空字符串 |
| gg_json_mode | int | 是 | 固定值 `1`（返回 JSON 格式）|

**响应格式（JSON）：**
```json
{
  "response": {
    "validationError": null,
    "...": "其他用户信息"
  }
}
```

**错误响应：**
- 如果 `validationError` 不为 null，表示登录失败

**中文解析方法：**
1. 发送 POST 请求到 `/rpc.php`，携带表单数据
2. 解析返回的 JSON，检查 `response.validationError` 字段
3. 从响应 cookies 中提取 `remix_userkey` 和 `remix_userid`
4. 后续请求在 header 中携带这些 cookies

---

### 2. 搜索书籍

**请求方式：** `GET`

**URL：** `https://z-library.sk/s/{查询词}`

**查询参数：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| e | int | 否 | 精确匹配，`1` 表示启用 |
| yearFrom | int | 否 | 起始年份 |
| yearTo | int | 否 | 结束年份 |
| languages[] | string | 否 | 语言过滤，可多次传入，如 `languages[]=english` |
| extensions[] | string | 否 | 格式过滤，如 `extensions[]=PDF` |
| page | int | 否 | 页码，从 1 开始 |

**支持的格式（Extension）：**
TXT, PDF, FB2, EPUB, LIT, MOBI, RTF, DJV, DJVU, AZW, AZW3

**支持的语言（Language）：**
arabic, chinese, english, french, german, japanese, russian, spanish 等（详见 const.py）

**中文解析方法：**
前置条件：必须先登录（库内强制要求），否则会抛错。
1. 发送 GET 请求到 `/s/{查询词}`
2. 响应为 HTML 页面，使用 BeautifulSoup 解析
3. 查找 `div#searchResultBox` 元素
4. 遍历所有 `div.book-item` 元素
5. 每个书籍信息在 `z-bookcard` 标签中，通过属性获取：
   - `id` - 书籍 ID
   - `isbn` - ISBN
   - `href` - 书籍详情页 URL
   - `publisher` - 出版社
   - `year` - 年份
   - `language` - 语言
   - `extension` - 格式
   - `filesize` - 文件大小
   - `rating` - 评分
   - `quality` - 质量评分
6. 封面图片在 `img` 标签的 `data-src` 属性中
7. 作者信息在 `div[slot="author"]` 中（分号分隔）
8. 书名在 `div[slot="title"]` 中
9. 总页数从页面 script 标签中解析，查找 `var pagerOptions` 和 `pagesTotal:`

**响应示例（HTML 片段）：**
```html
<div id="searchResultBox">
  <div class="book-item">
    <z-bookcard id="12345" isbn="978..." href="/book/12345" 
                publisher="Publisher Name" year="2020" language="english"
                extension="PDF" filesize="5 MB" rating="4.5" quality="90">
      <img data-src="https://.../cover.jpg">
      <div slot="author">Author1; Author2</div>
      <div slot="title">Book Title</div>
    </z-bookcard>
  </div>
</div>
```

---

### 3. 全文搜索

**请求方式：** `GET`

**URL：** `https://z-library.sk/fulltext/{查询词}`

**查询参数：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| type | string | 是 | 搜索类型：`phrase`（短语）或 `words`（单词）|
| e | int | 否 | 精确匹配 |
| yearFrom | int | 否 | 起始年份 |
| yearTo | int | 否 | 结束年份 |
| languages[] | string | 否 | 语言过滤 |
| extensions[] | string | 否 | 格式过滤 |
| page | int | 否 | 页码 |

**注意：**
- `phrase` 类型至少需要 2 个单词
- 其他参数与普通搜索相同

**中文解析方法：** 与普通搜索相同
前置条件：必须先登录（库内强制要求），否则会抛错。

---

### 4. 获取书籍详情

**请求方式：** `GET`

**URL：** `https://z-library.sk/book/{书籍ID}`

**中文解析方法：**
1. 发送 GET 请求到 `/book/{id}`
2. 响应为 HTML，使用 BeautifulSoup 解析
3. 查找 `div.row.cardBooks` 元素
4. 在 `z-cover` 标签中获取：
   - `title` 属性 - 书名
   - `img.image` 的 `src` - 封面图
5. 在 `div.col-sm-9` 中查找所有 `a` 标签获取作者列表
6. 在 `div#bookDescriptionBox` 中获取书籍描述
7. 在 `div.bookDetailsBox` 中解析详细信息：
   - `div.property_year` → 年份
   - `div.property_edition` → 版本
   - `div.property_publisher` → 出版社
   - `div.property_language` → 语言
   - `div.property_isbn` → ISBN10/ISBN13
   - `div.property_categories` → 分类
   - `div.property__file` → 格式和大小
8. 在 `div.book-rating` 中获取评分
9. 查找 `a.btn.btn-default.addDownloadedBook`：
   - 如果文本包含 "unavailable"，表示下载不可用
   - 否则 `href` 为下载链接

---

### 5. 通过 ID 获取书籍

同「获取书籍详情」API，直接构造 URL `/book/{id}` 访问即可。

---

### 6. 获取用户下载限制

**请求方式：** `GET`

**URL：** `https://z-library.sk/users/downloads`

**认证：** 需要携带登录 cookies

**中文解析方法：**
1. 发送 GET 请求到 `/users/downloads`
2. 查找 `div.dstats-info` 元素
3. 在 `div.d-count` 中获取下载统计，格式为 `"当前数/总数"`
4. 在 `div.d-reset` 中获取重置时间

**响应数据结构：**
```json
{
  "daily_amount": 5,
  "daily_allowed": 10,
  "daily_remaining": 5,
  "daily_reset": "14 hours 30 minutes"
}
```

---

### 7. 获取下载历史

**请求方式：** `GET`

**URL：** `https://z-library.sk/users/dstats.php`

**认证：** 需要登录 cookies

**查询参数：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| date_from | string | 否 | 起始日期，格式 `YY-MM-DD` |
| date_to | string | 否 | 结束日期，格式 `YY-MM-DD` |
| page | int | 否 | 页码 |

**中文解析方法：**
1. 发送 GET 请求到 `/users/dstats.php?date_from={from}&date_to={to}&page={page}`
2. 查找 `div.dstats-content` 元素
3. 如果存在 `p` 标签且文本包含 "Downloads not found"，表示无下载记录
4. 遍历所有 `tr.dstats-row` 行：
   - `div.book-title` - 书名
   - `td.lg-w-120` - 下载日期
   - `a` 标签的 `href` - 书籍 URL

---

### 8. 搜索公共书单

**请求方式：** `GET`

**URL：** `https://z-library.sk/booklists`

**查询参数：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| searchQuery | string | 否 | 搜索关键词 |
| order | string | 否 | 排序方式：`popular`（热门）、`date_created`（最新创建）、`date_updated`（最近更新）|
| page | int | 否 | 页码 |

**中文解析方法：**
1. 发送 GET 请求到 `/booklists?searchQuery={q}&order={order}`
2. 如果页面包含 `div.cBox1` 且文本包含 "On your request nothing has been found"，表示无结果
3. 遍历所有 `z-booklist` 标签：
   - `topic` 属性 - 书单名称
   - `href` 属性 - 书单 URL
   - `description` 属性 - 书单描述
   - `authorprofile` 属性 - 作者
   - `quantity` 属性 - 书籍数量
   - `views` 属性 - 浏览量
4. 书单中的书籍预览在 `a` 标签列表中，每个 `a` 标签包含 `z-cover`：
   - `id` 属性 - 书籍 ID
   - `author` 属性 - 作者
   - `title` 属性 - 书名
   - **注意**：源码将预览封面写到书单对象的 `cover` 字段上，而不是每本预览书对象上（实现细节如此）。
5. 总页数从 script 标签中的 `pagesTotal` 解析

---

### 9. 搜索私人书单

**请求方式：** `GET`

**URL：** `https://z-library.sk/booklists/my`

**查询参数：** 同公共书单搜索

**认证：** 需要登录 cookies

**中文解析方法：** 同公共书单搜索

---

### 10. 获取书单中的书籍

**请求方式：** `GET`

**URL：** `https://z-library.sk/papi/booklist/{书单ID}/get-books/{页码}`

**认证：** 需要登录 cookies

**中文解析方法：**
1. 从书单 URL 中提取书单 ID（`/booklists/{id}/...` 中的 id）
2. 发送 GET 请求到 `/papi/booklist/{id}/get-books/{page}`
3. 响应为 JSON 格式
4. 解析 `books` 数组，每本书包含：
   - `book.id` - 书籍 ID
   - `book.identifier` - ISBN
   - `book.href` - 书籍 URL
   - `book.cover` - 封面图 URL
   - `book.title` - 书名
   - `book.publisher` - 出版社
   - `book.author` - 作者（逗号分隔）
   - `book.year` - 年份
   - `book.language` - 语言
   - `book.extension` - 格式
   - `book.filesizeString` - 文件大小
   - `book.qualityScore` - 质量评分
5. 总页数从 `pagination.total_pages` 获取

**响应示例（JSON）：**
```json
{
  "books": [
    {
      "book": {
        "id": "12345",
        "identifier": "978-3-...",
        "href": "/book/12345",
        "cover": "https://.../cover.jpg",
        "title": "Book Title",
        "publisher": "Publisher",
        "author": "Author1, Author2",
        "year": "2020",
        "language": "english",
        "extension": "PDF",
        "filesizeString": "5 MB",
        "qualityScore": "4.5"
      }
    }
  ],
  "pagination": {
    "total_pages": 10
  }
}
```

---

### 11. 下载书籍

**请求方式：** `GET`

**URL：** 从书籍详情页获取的下载链接（`/download?...` 格式）

**认证：** 需要登录 cookies

**中文解析方法：**
1. 从书籍详情页解析下载链接（`a.addDownloadedBook` 的 `href`）
2. 发送 GET 请求到下载链接
3. 服务端返回文件内容
4. 注意：部分书籍在非 Tor 网络下显示 "Unavailable (use tor to download)"

---

## 数据结构

### BookItem（书籍对象）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | string | 书籍 ID |
| isbn | string | ISBN 号 |
| url | string | 书籍详情页 URL |
| cover | string | 封面图片 URL |
| name | string | 书名 |
| publisher | string | 出版社 |
| authors | array | 作者列表 |
| year | string | 出版年份 |
| language | string | 语言 |
| extension | string | 文件格式 |
| size | string | 文件大小 |
| rating | string | 评分 |
| quality | string | 质量评分 |
| description | string | 书籍描述（仅在详情页有） |
| download_url | string | 下载链接（仅在详情页有） |

### BooklistItem（书单对象）

| 字段 | 类型 | 说明 |
|------|------|------|
| name | string | 书单名称 |
| url | string | 书单 URL |
| description | string | 书单描述 |
| author | string | 书单创建者 |
| count | string | 书籍数量 |
| views | string | 浏览量 |
| books_lazy | array | 书籍预览列表 |

---

## 错误处理

| 异常 | 说明 |
|------|------|
| LoginFailed | 登录失败（邮箱或密码错误） |
| NoDomainError | 无可用域名 |
| EmptyQueryError | 搜索关键词为空 |
| NoIdError | 未提供书籍 ID |
| NoProfileError | 未登录就尝试访问需要认证的接口 |
| ParseError | HTML 解析错误 |
| ProxyNotMatchError | 代理列表格式错误 |

---

## 使用建议

1. **速率限制**：使用 Semaphore 限制并发数（默认 64）
2. **代理设置**：访问 Tor 域名时必须设置 SOCKS5 代理（如 `socks5://127.0.0.1:9050`）
3. **Cookie 管理**：登录后保存 cookies，在后续请求中携带
4. **错误重试**：对于网络错误可实现指数退避重试
5. **分页处理**：注意解析 `pagesTotal` 获取总页数
6. **onion 登录补充**：使用 onion 域名登录时，需要额外请求 `/?remix_userkey=...&remix_userid=...` 刷新 cookies（库内已实现）。

---

## 枚举类型参考

### Extension（文件格式）
```python
TXT, PDF, FB2, EPUB, LIT, MOBI, RTF, DJV, DJVU, AZW, AZW3
```

### Language（语言）
常用语言：
- `english`, `chinese`, `french`, `german`, `japanese`, `russian`, `spanish`
- 完整列表见 `const.py`

### OrderOptions（书单排序）
- `popular` - 热门
- `date_created` - 最新创建
- `date_updated` - 最近更新

---

**文档生成时间：** 2026-02-04  
**分析工具：** opencode AI 助手  
**源码版本：** zlibrary Python Async API
