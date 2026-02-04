# Z-Library RESTful API 逆向说明（Codex）

> 本文档由 Codex AI 助手依据仓库源码（`src/zlibrary`）逆向梳理，目标域名 `z-library.sk`

## 基础信息

| 项目 | 值 |
|------|-----|
| 主站域名 | `https://z-library.sk/` |
| Tor 书库域名 | `http://bookszlibb74ugqojhzhg2a63w5i2atv5bqarulgczawnbmsb6s6qead.onion` |
| 登录域名 | `https://z-library.sk/rpc.php` |
| Tor 登录域名 | `http://loginzlib2vrak5zzpcocc3ouizykn6k5qecgj2tzlnab5wcbqhembyd.onion/rpc.php` |
| 默认 UA | Chrome 96（见 `util.HEAD`） |
| 默认超时 | 180s，总连接并发限制 64（见 `AsyncZlib.__semaphore`） |

## 认证方式

登录使用表单 POST，成功后服务端通过 cookie 维持会话。关键 cookie：
- `remix_userkey`
- `remix_userid`

后续所有需要身份的请求（搜索、书单、下载相关）都要带上上述 cookie。
**注意**：库实现要求登录后才能调用 `search()` / `full_text_search()`，未登录会抛 `NoProfileError`。
如果使用 onion 域名，登录成功后还会通过 `/?remix_userkey=...&remix_userid=...` 额外请求一次以刷新 cookies。

---

## API 端点与解析

### 1. 登录
- **Method**: `POST`
- **URL**: `/rpc.php`
- **表单参数**：`isModal=true`, `email`, `password`, `site_mode=books`, `action=login`, `isSingleLogin=1`, `redirectUrl=`, `gg_json_mode=1`
- **响应**: JSON，关键信息在 `response` 字段；若 `response.validationError` 存在则表示失败。
- **中文解析方法**：发送表单 → 解析 JSON → 抛错条件为 `validationError` 非空 → 从响应 cookie 中提取 `remix_userkey/remix_userid` 并缓存。

### 2. 普通搜索
- **Method**: `GET`
- **URL**: `/s/{query}`
- **查询参数**: `e=1`(精确)；`yearFrom`/`yearTo`; `languages[]=lang`；`extensions[]=ext`；`page`
- **中文解析方法（HTML）**：`div#searchResultBox` → 遍历内部 `div.book-item` 下的 `z-bookcard`；直接读取属性 `id/isbn/href/publisher/year/language/extension/filesize/rating/quality`，作者在 `div[slot="author"]`（分号拆分），书名在 `div[slot="title"]`，封面在 `img` 或嵌套 `img` 的 `data-src`。脚本标签里查找包含 `var pagerOptions` 的文本，截取 `pagesTotal` 作为总页数。

### 3. 全文搜索
- **Method**: `GET`
- **URL**: `/fulltext/{query}`
- **查询参数**: `type=phrase|words`（必填），其余同普通搜索；`phrase` 至少两词。
- **解析**: 同普通搜索 HTML 解析流程。

### 4. 书籍详情 / 通过 ID 获取
- **Method**: `GET`
- **URL**: `/book/{book_id}`
- **中文解析方法（HTML）**：`div.row.cardBooks` 为根；`z-cover` 的 `title` 为书名，`img.image@src` 为封面；`div.col-sm-9 a` 列表给出作者及作者链接（需用 `mirror` 前缀并 `quote` 编码）；`div#bookDescriptionBox` 为简介；`div.bookDetailsBox` 下：
  - `property_year/edition/publisher/language` → 各字段值在子节点 `div.property_value`
  - 多个 `div.property_isbn` → `div.property_label` 作为键，`div.property_value` 作为值
  - `div.property_categories` → 分类文本及首个 `a@href` 组成分类链接
  - `div.property__file` → 拆分得到 `extension` 与 `size`
  - `div.book-rating` → 去空格后的评分字符串
  - `a.btn.btn-default.addDownloadedBook` → 若文本含 `unavailable` 则说明需 Tor；否则 `href` 即下载链接（需前缀镜像域名）

### 5. 搜索公共书单
- **Method**: `GET`
- **URL**: `/booklists`
- **查询参数**: `searchQuery`, `order`（`popular`/`date_created`/`date_updated`），`page`
- **中文解析方法（HTML）**：若存在 `div.cBox1` 且含 “On your request nothing has been found” 则无结果；遍历 `z-booklist` 标签，读取属性 `topic`→书单名、`href`→URL、`description`→描述、`authorprofile`→作者、`quantity`→数量、`views`→浏览量；内部 `a` 标签里的 `z-cover` 提供预览书信息（`id/author/title`）。**注意**：源码将预览封面写到书单对象的 `cover` 字段上，而不是每本预览书对象上。分页总数同样从脚本文本里的 `pagesTotal` 解析。

### 6. 搜索私人书单
- **Method**: `GET`
- **URL**: `/booklists/my`
- **查询参数**: 同公共书单；**需要登录 cookie**。
- **解析**: 与公共书单一致。

### 7. 书单条目（书单内书籍）
- **Method**: `GET`
- **URL**: `/papi/booklist/{booklist_id}/get-books/{page}`
- **查询参数**: 无
- **认证**: 需要登录 cookie
- **响应**: JSON
- **中文解析方法**：从书单 URL 取倒数第二段作为 `booklist_id`；请求后解析 `books` 数组：`book.id`、`identifier`(ISBN)、`href`、`cover`、`title`、`publisher`、`author`（逗号分隔转数组）、`year`、`language`、`extension`、`filesizeString`、`qualityScore`。分页信息在 `pagination.total_pages`。

### 8. 下载额度
- **Method**: `GET`
- **URL**: `/users/downloads`
- **认证**: 需要登录 cookie
- **中文解析方法（HTML）**：`div.dstats-info` 下 `div.d-count` 文本形如 `5/10` → 当前/上限；`div.d-reset` 提供重置时间（若缺失则为空）。可据此计算剩余额度。

### 9. 下载历史
- **Method**: `GET`
- **URL**: `/users/dstats.php`
- **查询参数**: `date_from=YY-MM-DD`, `date_to=YY-MM-DD`, `page`
- **认证**: 需要登录 cookie
- **中文解析方法（HTML）**：`div.dstats-content` 为容器；若内部 `p` 文本含 “Downloads not found” 则无记录；遍历 `tr.dstats-row`，取 `div.book-title` 为书名，`td.lg-w-120` 为日期，首个 `a@href` 拼接镜像域名得到书籍链接。

### 10. 书籍下载
- **Method**: `GET`
- **URL**: 来源于书籍详情页 `a.addDownloadedBook@href`
- **认证**: 需要登录 cookie；若详情页提示不可用，则需切换 Tor 域名与 SOCKS5 代理。
- **说明**: 直接访问链接返回文件流；库层未做额外处理。

---

## 数据模型速查

- **BookItem**：`id`、`isbn`、`url`、`cover`、`name`、`publisher`、`authors[]`、`year`、`language`、`extension`、`size`、`rating`、`quality`、`description`、`categories/categories_url`、`download_url`
- **BooklistItem**：`name`、`url`、`description`、`author`、`count`、`views`、`books_lazy[]`（预览书，含 `id/author/title/cover`）
- **Downloads记录**：`name`、`date`、`url`

## 异常与错误信号

| 源码异常 | 场景 |
|---------|------|
| LoginFailed | 登录响应中 `validationError` 非空 |
| NoProfileError | 未登录即调用需要会话的方法 |
| EmptyQueryError | 搜索/全文搜索缺少关键词 |
| NoIdError | `get_by_id` 未提供 ID |
| ProxyNotMatchError | 代理参数非 list |
| ParseError | HTML/JSON 结构与预期不符 |
| NoDomainError | 找不到工作镜像（仅理论分支） |

## 使用提示

- 访问 Tor 域名时必须配置 SOCKS5 代理，否则退出。示例：`proxy_list=['socks5://127.0.0.1:9050']`。
- 默认并发为 64，可通过 `disable_semaphore=True` 关闭限流。
- 搜索/书单页均通过 HTML 解析获取分页信息（脚本里的 `pagesTotal`），调用方需要维护 `page` 与 `count` 参数。
- 下载链接只在详情页动态生成，不要硬编码路径。

---

**生成时间：2026-02-03**  
**依据源码：`src/zlibrary`（commit 现状，未标注版本号）**  
**作者：Codex AI 助手**
