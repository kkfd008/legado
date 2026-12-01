# legado 全模块性能优化审查报告

| 项 | 内容 |
|---|---|
| 审查日期 | 2026-12-01 |
| 代码基线 | `af5ef4d7e`（`master`，与 `origin/master` 一致；同步时远程因代理 502 / SSL EOF 未连通） |
| 审查范围 | `app/src/main/java/io/legado/app/` 全模块，827 个 Kotlin 文件 / 约 123,829 行；`ui/` 占 65,897 行（53%） |
| 方法 | 静态代码审查（8 个域并行子代理 + 主代理两段式评审 + 16 处行号抽查） |
| 交付形态 | **仅报告**。未修改任何业务代码/资源/构建配置，未编译，未提交 |
| 结论性质 | 全部为**静态推断**，数量级均需运行态验证；不冒充实测数据 |

---

## 一、摘要

### 1.1 发现统计

| 域 | 审查范围 | P0 | P1 | P2 | 小计 |
|---|---|---:|---:|---:|---:|
| T1 阅读核心与分页 | `ui/book/read/**`、`ReadBook.kt`、排版 provider | 0 | 3 | 1 | 4 |
| T2 全文搜索与大书 | `searchContent/**`、`ReadBookViewModel`、`IntentData` | 1 | 3 | 1 | 5 |
| T3 书架 / 列表 / UI 渲染 | 书架 Adapter、`BookInfoActivity`、通用 Adapter 基座 | 1 | 5 | 3 | 9 |
| T4 规则引擎与网络 | `analyzeRule/**`、`webBook/**`、`help/http/**`、`JsExtensions` | 0 | 7 | 3 | 10 |
| T5 数据库 / 持久化 / 备份 | `data/**`、`help/storage/**`、`ACache`、`BookHelp` | 2 | 5 | 2 | 9 |
| T6 缓存下载与后台服务 | `CacheBook`、`service/**`、协程封装 | 1 | 7 | 3 | 11 |
| T7 漫画 / 图片 / 自定义 View | `ui/book/manga/**`、`ui/widget/image/**`、Glide | 3 | 2 | 5 | 10 |
| T8 启动 / 全局 / 内存泄漏 | `App.kt`、`AppConfig`、`ACache`、静态容器 | 0 | 2 | 4 | 6 |
| **原始合计** | | **8** | **34** | **22** | **64** |
| **去重后**（T3-P0 与 T5-P1 合并为 P0-01） | | **7** | **33** | **22** | **62** |

### 1.2 一句话结论

**项目的性能基座其实做得不错** —— 主排版异步到 IO 线程并增量产出、DiffUtil 在后台线程计算、payload 局部刷新、共享 RecycledViewPool、OkHttp 单例与连接池、并发有界（`flatMapMerge`/`Semaphore`）、Rhino 已有编译脚本缓存、书架 Flow 有生命周期门控与 `conflate` 合并。

**问题集中在「热路径绕开了已做好的基座」**：`onBind` 内直连同步 DAO、事件直接 `notifyDataSetChanged`、每次 bind 重建 Drawable/Glide 请求、每翻一页 2 次 DB 写、每张图重新编译 JS、每次刷新全表重查。另有 4 类确定性内存风险：EPUB 导出整本常驻、漫画长图不限高解码、恢复备份逐条事务、两个只增不减的静态容器。

### 1.3 Top 5 优先项（按「收益 ÷ 风险」排序）

| 序 | 编号 | 问题 | 为什么排前面 |
|---|---|---|---|
| 1 | **P0-03** | 恢复备份逐条 `insert` + N+1，无事务 | 改动局限在 `Restore.kt`，项目里已有 `insert(*arr)` 批量范式可直接抄，收益随数据量线性放大，回归面小 |
| 2 | **P0-06** | PhotoDialog `DownsampleStrategy.NONE` 原图解码 | 2 行配置改动，消除 4000×6000 插画约 96MB 的单次分配；低频但确定性 OOM |
| 3 | **P0-01** | 书架 Flow 全表重算 | 首屏最高频路径，任何 books 表写入都触发；但涉及 SQL 下推与 Room migration，排在能快速验证的项之后更稳 |
| 4 | **P0-04** | EPUB 导出整本常驻内存 | 大书导出的确定性 OOM；需惰性资源/临时文件改造，回归面较大 |
| 5 | **P0-05** | 漫画长条图只限宽不限高 | 长条漫画确定性 OOM；与缩放手势、Epaper 滤镜强耦合，需连动校准 |

> 另有一批**低风险 quick wins** 集中在批次 A（见第七章）：OkHttp 重试响应未关闭、`List.contains` O(N²) 去重、`CompositeCoroutine` 只增不减、`ACache` 潜在死循环、`ProgressManager` 静态监听器残留、`ContentProcessor.patternCache` 无淘汰、Release 日志 eager 拼接。这些多为几行改动，建议与 P0 项同批上线。

---

## 二、方法与纪律

按 Superpowers 工程方法论执行，适配为「审查类任务」：

1. **规格确认** — 已确认：只出报告 / 全模块 / 可执行级建议。设计文档 `.workbuddy/perf-audit/DESIGN.md`，实施计划 `.workbuddy/perf-audit/PLAN.md`。
2. **未开隔离工作区** — 全局规则禁止创建 git worktree；且本任务不改代码，无需隔离区。
3. **并行派单** — 8 个域各派一个全新上下文子代理，统一七要素输出模板（位置 / 证据 / 机理 / 收益 / 风险 / 改法 / 验证）+「已做对 / 覆盖说明 / 自评」。
4. **TDD 的适配** — 本任务不产生实现代码，故无 RED-GREEN 循环；以「证据可复核」替代：每条发现必须给出 `文件:行号` 与真实代码片段，主代理抽查 16 处（跨 8 个域）**全部与磁盘代码一致**。
5. **两段式评审** — ① 规格符合度：七要素齐全、覆盖重点检查点；② 结论质量：证据可复核、无臆测、不与已修复项重复。未发现 Critical（臆造行号 / 结论矛盾）项；1 处跨模块重复已合并。
6. **已修复项隔离** — 全文搜索专项（多关键字缓存 / 20000 上限 / IntentData TTL / largeHeap）、`TagSelectDialog` 背景 lazy 复用、备份入口改动，各子代理均先核实仍在，未当作新发现。
7. **一处前提校准** — 项目笔记里的「Rhino 禁 ES6」与代码不符：`RhinoScriptEngine.kt:323-324` 实际是 `Context.VERSION_ES6` + `setInterpretedMode(true)`。本报告结论以代码为准。

**严重度定义**：P0 = 大数据量下 ANR / OOM / 分钟级卡顿，或每次操作全量重算；P1 = 高频路径（滚动 / 翻页 / 解析 / 启动）可感知浪费；P2 = 局部或低频改善。所有「数量级」均为静态推算，标注为待运行态验证。

---

## 三、P0 发现（7 条，完整七要素）

### P0-01 [T3+T5 合并] 书架 Flow：`books` 表任意写入触发「全表 SELECT * + 内存全量排序 + 全量 Diff」

- **位置**：`data/dao/BookDao.kt:54-60`；`ui/main/bookshelf/style1/books/BooksFragment.kt:167-170, 217-221`；`style2/BookshelfFragment2.kt:191-199`；`utils/FlowExtensions.kt:243-247`；`style1/books/BaseBooksAdapter.kt:24-38`
- **证据**（已抽查核对）：
```kotlin
// BookDao.kt:54-60
@Query("""select * from books where type & ... > 0 and type & ... = 0""")
fun flowRoot(): Flow<List<Book>>
@Query("SELECT * FROM books order by durChapterTime desc")
fun flowAll(): Flow<List<Book>>
```
```kotlin
// BooksFragment.kt:167 / :217-221
appDb.bookDao.flowByGroup(groupId, appDb.bookGroupDao.idsSum, ...).map { list -> /* 内存排序 */ }
}.conflate().flowOn(Dispatchers.Default).collect { list -> booksAdapter.setItems(list); delay(50) }
```
- **机理**：`flowWithLifecycleAndDatabaseChangeFirst` 把 `BOOK_TABLE_NAME` 的 InvalidationTracker 作为触发器，book 表**任何**写入（翻章保存 `durChapterTime`、刷新目录、标签/分组改动）都让 `flowByGroup` 重跑 `SELECT *`（含 `intro`、`tocHtml` 大字段）→ Room 重建 N 个 `Book` → `.map` 在 Default 上做 `sortedBy`/`sortedWith` 全量排序 → `setItems` 触发 `AsyncListDiffer` 的 O(N) `areItemsTheSame`/`areContentsTheSame`（每个 item 比 11 个字段并调 `getDisplayCover()`/`getUnreadChapterNum()`）。链条为 `O(N) SQL + O(N) 反序列化 + O(N log N) 排序 + O(N) diff + O(N) 新列表`。批量刷目录 M 本时即使有 `conflate` + `delay(50)`，每次落地仍是全量重算。`bookSort == 6`（按文件大小）更糟：`getFileSize()` 的 `cachedFileSize` 是 `@Ignore` 实例字段，Room 每次新建 Book 必然失效，导致 N 次 `DocumentFile.length()` IPC / `File.length()` stat。另 `idsSum`、`getByID` 两个同步 DAO 直接在 `lifecycleScope.launch`（Main）求值。
- **收益**：消除「写一本 → 重算全表」放大效应。N=2000、批量更新 200 本时，Book 对象反序列化量从 ~4×10⁵ 降到增量级，全量排序从 200 次 `O(N log N)` 降到 0~1 次（**待运行态验证**）。
- **风险**：排序键变化（按最近阅读排序时 `durChapterTime` 改变位置）必须处理，否则顺序错乱；`flowByGroup` 的位运算过滤条件 SQL 化后必须与 Kotlin 判定逐位一致；`AsyncListDiffer` 要求新 List 为新引用，不能就地改；新增索引需 `AutoMigration(81→82)`，项目开了 `fallbackToDestructiveMigration()`，迁移缺失会**清库**。
- **改法**：
  1. 排序下推 SQL：按 `bookSort` 选不同 DAO 方法（`ORDER BY durChapterTime DESC` 等），删掉 `.map` 里的 `sortedBy`；中文排序 `cnCompare` 保留但预计算 key。
  2. `collect` 前加 `debounce(150)` 或 `distinctUntilChangedBy { it.map { it.bookUrl to it.durChapterTime } }`，把批量写入合并成一次；保留 `submitList` 的 DiffUtil（这层已做对）。
  3. `idsSum`/`getByID` 移入 `withContext(IO)` 预取；`getFileSize()` 改跨发射缓存（`ConcurrentHashMap<bookUrl, Pair<size,lastModified>>` 或落库一列）。
  4. 新增 `index_books_durChapterTime`/`index_books_order`/`index_books_group`，通过 `@Entity(indices=...)` 声明 + schema 导出，**不要依赖 destructive fallback**。
  5. 同步治理 `BookController.kt:78-82`、`BookshelfManageActivity.kt:288-290`、`CacheActivity.kt:242` 的同类内存排序。
- **验证**：`EXPLAIN QUERY PLAN` 确认走索引、无 `USE TEMP B-TREE FOR ORDER BY`；在 `.map` 打点，模拟 50 次 `bookDao.update` 对比 map 执行次数与 `list.size`；Profiler 对比 `Book.<init>` 分配数；回归 8 种排序 × 升降序 × 分组隐藏，逐项比对顺序一致。

---

### P0-02 [T2] 全文搜索分页游标只记「位置」不记「章节内容」，同一大章被反复整章读盘 + 全量预处理

- **位置**：`ui/book/searchContent/SearchContentViewModel.kt:71-74, 83-85, 192-204`
- **证据**（已抽查核对）：
```kotlin
// :71-74
val chapterContent = BookHelp.getContent(book, chapter)
    ?: return ChapterSearchOutcome(searchResultsWithinChapter, startPosition, true)
coroutineContext.ensureActive()
// :83-85
val mContent = processor.getContent(book, chapter, chapterContent, useReplace = replaceEnabled).toString()
// :195-204
if (outcome.finished) { chapterIdx++; posInChapter = 0 }
else { val lastKeywordLength = ...; posInChapter = outcome.lastPositionInChapter + lastKeywordLength; break }
```
- **机理**：`searchPage` 在本章未搜完时 `break`，只把 `chapterIdx / posInChapter` 写回游标；下次 `loadNextPage()` 对**同一章**重新执行 `BookHelp.getContent`（`BookHelp.kt:407` 每次 `file.readText()` 全章读盘）与 `ContentProcessor.getContent(...).toString()`（全套替换/简繁/重分段/逐段缩进）。单章命中 H 次则该章被完整加载预处理 `ceil(H / 500)` 次。最坏场景（关闭长章拆分 + 搜单字高频词）：20MB 单章 × 40 页 ≈ **800MB 重复读盘**、累计分配约 GB 级。而 `searchPosition` 本身只从 `startPosition` 往后扫，重复成本完全来自内容获取层。
  **与已修复项的区别**：专项修的是「一章内怎么找」（匹配算法 O(m×k×n)），本条是「每页重新造一遍整章文本」，属不同层次，缓存匹配位置对此无效。`.repro/gen_test_book.py` 的 200 章×100KB 测试书每章约 500 次命中恰好不触发，所以专项复现脚本没抓到。
- **收益**：把该章处理后文本与「该章全部命中位置」在搜索会话内缓存，40 次降为 1 次；IO 与预处理 CPU 按倍数下降。
- **风险**：缓存整章 String 抬高常驻峰值，须限制只缓存 1 章、用完即释放；`resultCountWithinChapter` 当前按**本页**从 0 编号（`:87-99`），改成一次产出全章结果再切片必须改为全章绝对序号，否则 `ReadBookViewModel.kt:467` 的兜底重定位错位；新搜索/停止/页面销毁必须清缓存，否则大字符串泄漏到下一次会话。
- **改法**：ViewModel 增 `cachedChapterIndex / cachedContent / cachedPositions`；`chapterIdx` 变化时才读盘+预处理并一次 `searchPosition(cachedContent, query, 0, MAX_RESULT_TOTAL)`；每页只按 `posInChapter` 切片构造 `SearchResult`；`searchChapter` 拆成纯构造结果函数；`initPageSearch()`/`startContentSearch()` 清空缓存；`searchPosition` 调用点补 `withTimeoutOrNull(30_000)`（当前全链路无超时，只能靠 20000 上限与手动停止兜底）。
- **验证**：扩展 `SearchOOMReproTest` 新增 `rep7_分页重复加载`：关闭拆分生成 20MB 单章，连续 40 次翻页，对 `BookHelp.getContent` 与 `getContent` 打计数桩，断言改前 40 次 / 改后 1 次，并打印 `allocated()` 与耗时；真机在 `.repro/test_book_20mb.txt` 搜「的」滑到底，对比 GC 次数与帧耗时。

---

### P0-03 [T5] 恢复备份逐条 `insert` + N+1 查询，整个恢复过程无事务包裹

- **位置**：`help/storage/Restore.kt:104-129, 139-143, 180-193`；`data/dao/BookTagDao.kt:30-31`；`data/dao/ReadRecordDao.kt:38-42`
- **证据**（已抽查核对）：
```kotlin
// Restore.kt:118-127
if (appDb.bookDao.has(book.bookUrl)) {
    try { appDb.bookDao.update(book) }
    catch (_: SQLiteConstraintException) { appDb.bookDao.insert(book) }
} else { newBooks.add(book) }
// :139-143
fileToListT<BookTag>(path, "bookTag.json")?.let {
    it.forEach { bookTag -> appDb.bookTagDao.insert(bookTag) }
}
```
- **机理**：`bookshelf.json` 对每本做 `has()` 点查（`select exists(...)`）+ `update`/`insert`，即 2N 次 DAO 调用（教科书式 N+1）；`readRecord.json` 每条再做一次 `getReadTime()`；`BookTagDao.insert` 是单参数 `@Insert`，Room 为每条开独立事务。对比同文件其它 13 张表用 `insert(*it.toTypedArray())`（一个事务），事务提交次数从「约 20 次」退化为「N+T+R 次」。N+T+R 在成熟书架上可达数千至上万，每次事务一次 WAL 写入与 sync；且逐条事务每次触发 books 表 invalidation，若有书架 Flow 存活会被放大成 N 次全表重查（与 P0-01 叠加）。中途失败还留下半恢复状态。项目里 `TocViewModel.kt:45-48`、`BookInfoViewModel.kt:224-227` 等 15 处已用 `runInTransaction { delByBook(...); insert(*toc) }`，恢复路径是唯一遗漏。
- **收益**：事务次数从约 1 万级压到数十级；`has()` 的 N 次点查换一次 `SELECT bookUrl FROM books` 建 `HashSet`；恢复耗时预计从分钟级降到秒级（**待运行态验证**）。
- **风险**：必须保留「已存在则 update」语义，改用 `OnConflictStrategy.REPLACE` 会整行覆盖、丢失本机较新的 `durChapterPos`/`readConfig`；`catch (SQLiteConstraintException)` 说明历史上有 `name+author` 唯一索引冲突，批量化后单条冲突会让整个事务回滚，需逐条降级；`readRecord` 的「仅当备份时间大于本机时间才写入」跨设备合并语义不能丢；`bookSource.json` 走旧格式兼容分支，不能改备份文件名与 JSON 结构。
- **改法**：
  1. `bookTag`/`readRecord` 两个纯逐条循环改为 `insert(*it.toTypedArray())`（`BookTagDao` 加 vararg 重载），并按表分组用 `appDb.runInTransaction { }` 包裹（**不要**把整个 `restore()` 包成一个超长事务，WAL 会膨胀）。
  2. `bookshelf.json`：一次 `appDb.bookDao.allBookUrls`（已有 `SELECT bookUrl FROM books`）建 `HashSet`，内存分出 `toUpdate`/`toInsert`，再 `runInTransaction { update(*toUpdate); insert(*toInsert) }`。
  3. `readRecord`：一次 `readRecordDao.all` 建 `(deviceId, bookName) -> readTime` 映射，内存完成比较过滤后批量 insert。
- **验证**：用 `SupportSQLiteDatabase` 代理统计 `beginTransaction` 次数，构造 3000 本 + 5000 书签 + 2000 阅读记录，改前约 1 万级 / 改后数十级；`invalidationTracker.addObserver` 计数 books 表失效次数；Instrumented test 对比恢复前后 `bookDao.all` 逐字段相等，专门覆盖「本机进度比备份新」与「name+author 冲突」。

---

### P0-04 [T6] EPUB 导出把整本书常驻内存后才一次性写盘，大书必然 OOM

- **位置**：`service/ExportBookService.kt:573-581, 370-373`；关联 `:595-624`、`help/book/BookContent.kt:12-14`
- **证据**（已抽查核对）：
```kotlin
// :573-581
}.collectIndexed { index, exportChapter ->
    postEvent(EventBus.EXPORT_BOOK, book.bookUrl)
    exportProgress[book.bookUrl] = index
    val (title, chapterResource, resources, chapter) = exportChapter
    epubBook.resources.addAll(resources)
    if (chapter.isVolume) parentSection = epubBook.addSection(title, chapterResource)
// :370-373
val bookDoc = fileDoc.createFileIfNotExist(filename)
bookDoc.openOutputStream().getOrThrow().buffered().use { bookOs ->
    EpubWriter().write(epubBook, bookOs)
}
```
- **机理**：`setEpubContent()` 并发生成每章 `ExportChapter`，`collectIndexed` 把**全部章节**的 `Resource` 与 `Section` 累加进 `epubBook`，直到最后 `EpubWriter().write()` 才落盘 → 内存峰值 `O(全书章节数 × 单章 XHTML)`。正文副本链再放大：`BookHelp.getContent` 整章 `readText()` → `ContentProcessor.getContent` 的多份中间 String 与 `textList` → `BookContent.toString()` 又一份整章 String → `fixPic` 的 `split("\n")` + `StringBuilder` 再 2 份 → XHTML 包装。3000 章 × 4KB 正文约 36~48MB 常驻，叠加 `Resource`/`String`/zip 缓冲，低端机（128~256MB 堆）易 OOM。对比 TXT 路径 `exportTxt()`（`:250-267`）是 `bufferedWriter` 逐章流式写，内存 `O(1 章)`。
- **收益**：内存从 `O(N 章)` 降到 `O(并发窗口 × 1 章)`，消除大书导出 OOM 与 GC 抖动（**待运行态验证**）。
- **风险**：epublib 的 `EpubWriter` 需要完整 `EpubBook`（TOC + resources）才能生成 `content.opf`/`toc.ncx`，直接流式写会破坏卷目录层级（`parentSection`）、封面/`Images/` 相对路径与 zip 条目顺序；`CustomExporter` 分割导出另有一套语义；中途取消会留下半截 zip。
- **改法**：
  1. 保留「内存构造 EpubBook」语义，章节正文改为惰性资源：用 epublib `LazyResource`/`LazyResourceProvider`（项目在 `setCover():512-515` 已用过）注册 provider，`epubBook.resources` 只持 N 个轻量对象，provider 内按需 `getContent` + `fixPic` + 模板渲染。
  2. 或手工 `ZipOutputStream` 按固定顺序写 `mimetype`/`container.xml`/`content.opf`/`toc.ncx`，再逐章 `putNextEntry` 写 `Text/chapter_i.html`；TOC 只预收集 `title + index`。
  3. 写临时文件 `xxx.epub.tmp`，成功后原子 rename；`fixPic` 改逐行 `append` + `matcher.appendReplacement`，消除反复 `replace` 拷贝。
- **验证**：Profiler Memory 视图对同一本 3000 章书导出改前/改后，记录 Java heap 峰值与 GC 次数；在 `collectIndexed` 与 `EpubWriter.write` 埋点 `totalMemory()-freeMemory()`，确认改后不随章节数线性增长；回归卷目录层级、图片路径、`exportToWebDav`、分割导出、导出中取消不残留文件。

---

### P0-05 [T7] 漫画页解码只限宽不限高，长条图按原始高度整张进内存

- **位置**：`model/BookCover.kt:150-154`；`res/layout/item_book_manga_page.xml:11`；`ui/book/manga/recyclerview/MangaVH.kt:103`；`MangaLayoutManager.kt:10`
- **证据**（已抽查核对）：
```kotlin
// BookCover.kt:150-154
return ImageLoader.load(context, path)
    .apply(options)
    .override(context.resources.displayMetrics.widthPixels, SIZE_ORIGINAL)
    .diskCacheStrategy(DiskCacheStrategy.ALL)
    .skipMemoryCache(true).let { ... }
```
- **机理**：`override(屏宽, SIZE_ORIGINAL)` 不按 View 尺寸做 `inSampleSize` 下采样。Webtoon 长条漫画单页常见 1000×10000~30000px，解码约 43~130MB/页。item 用 `WRAP_CONTENT` + `FIT_XY`，高度随原图比例被撑到数万像素；`MangaLayoutManager.getExtraLayoutSpace()` 预布局屏高 3/4，叠加 `RecyclerViewPreloader` 默认 10 页，同时存活 2~4 张巨图，峰值可达 100~400MB。`largeHeap` 不构成豁免（项目已开启，不重复建议）。
- **收益**：按屏高上限 override 或超高图分块后，单页从约 100MB 降到约 8MB（**约 10×，待运行态验证**）。
- **风险**：`WebtoonRecyclerView.onScale()` 对整棵 RecyclerView 做 0.5~3 倍 `scaleX/scaleY`，降分辨率在放大时明显模糊，需按 `currentScale` 动态提高 target 或放大时高清重载；横屏 `FIT_CENTER` 留白行为改变；`FIT_XY` 固定高度引入二次缩放失真；override 变化会改变 `Epaper/Grayscale` 变换结果与磁盘缓存 key（须与 P0-07 联动）。
- **改法**：① `override(w, h * MAX_PAGE_SCREEN_RATIO)` + `DownsampleStrategy.CENTER_INSIDE`；② `outHeight > 4096` 的图用 `BitmapRegionDecoder` 分块或 `SubsamplingScaleImageView`，每 item 只持可见区 1~2 个 tile；③ `MangaVH.onResourceReady` 用 `intrinsicWidth/Height` 显式设 `itemView.height`，去掉 `WRAP_CONTENT`；④ 收窄 `getExtraLayoutSpace()` 并迁移到 `calculateExtraLayoutSpace()`。
- **验证**：Allocation Tracker 过滤 `BitmapFactory.decode*`，长图章节连续翻 30 页记录单次 Bitmap 分配与峰值；`dumpsys meminfo` 看 Graphics 列；对比 `bitmap.byteCount` 与 OOM/`onLowMemory` 触发次数。

---

### P0-06 [T7] PhotoDialog 以 `DownsampleStrategy.NONE` 原图解码大图

- **位置**：`ui/widget/dialog/PhotoDialog.kt:52, 64-67`（路径已核实，位于 `ui/widget/dialog/`）；`res/layout/dialog_photo_view.xml:7`
- **证据**：
```kotlin
// PhotoDialog.kt:52-58
ImageLoader.load(requireContext(), file)
    .error(R.drawable.image_loading_error)
    .dontTransform()
    .downsample(DownsampleStrategy.NONE)
    .diskCacheStrategy(DiskCacheStrategy.NONE)
    .into(binding.photoView)
```
- **机理**：`dontTransform()` + `DownsampleStrategy.NONE` 让 Glide 以 `inSampleSize = 1` 解码整张原图；另一条路径 `PhotoDialog.kt:45-47` 的 `ImageProvider.get(src)?.let { binding.photoView.setImageBitmap(it) }` 直接使用 LruCache 中的原尺寸 Bitmap。4000×6000 插画 = 96MB，`PhotoView.MAX_SCALE = 2.5f` 意味着放大时整张大纹理参与绘制；`diskCacheStrategy(NONE)` 使反复打开同一张图每次重新解码。
- **收益**：改 `override(screenW, screenH)` + `CENTER_INSIDE` 后单图约 8MB（**约 10×，待运行态验证**）。
- **风险**：这是「查看原图」场景，双击放大到 2.5× 时降采样会模糊，需两级加载（低清先显示，放大时按 `mScale` 触发高清重载 + `dontAnimate()`）；`dontTransform()` 语义必须保留；`ImageProvider.get(src)` 分支不走 Glide，需单独改用 `ImageProvider.getImage(book, src, w, h)`（`:188-214` 已有按尺寸解码）。
- **改法**：`RequestOptions().override(screenW, screenH).downsample(CENTER_INSIDE)`，去掉 `downsample(NONE)`，保留 `dontTransform()`；放大态按需二次请求 NONE 版本；`ImageProvider` 分支改带 `width/height` 的重载。
- **验证**：Profiler 记录打开大图前后 Bitmap 分配；`Bitmap.getAllocationByteCount()` 对比；`dumpsys gfxinfo` / FrameTimeline 统计双击缩放期间 jank 帧。

---

### P0-07 [T7] `EpaperTransformation` 分配与输出等大的 `IntArray` 并做 O(W×H) Java 逐像素循环

- **位置**：`ui/book/manga/entities/EpaperTransformation.kt:45-54`；`recyclerview/MangaAdapter.kt:263`；`config/MangaEpaperDialog.kt:34`
- **证据**（已抽查核对）：
```kotlin
// EpaperTransformation.kt:45-54
val pixels = IntArray(outWidth * outHeight)
resultBitmap.getPixels(pixels, 0, outWidth, 0, 0, outWidth, outHeight)
for (i in pixels.indices) {
    val pixel = pixels[i]
    val gray = Color.red(pixel)
    pixels[i] = if (gray < threshold) Color.BLACK else Color.WHITE
}
resultBitmap.setPixels(pixels, 0, outWidth, 0, 0, outWidth, outHeight)
```
- **机理**：`outWidth/outHeight` 是 Glide 按 override 解码的目标尺寸（P0-05 下为 `1080 × 原始高度`）。执行期间同时存活三份同尺寸内存：`toTransform`、`resultBitmap`、`IntArray`，以 1080×18000 计约 230MB/页。Java 层 1944 万次迭代 + 每次 `Color.red()`，单页数百 ms~秒级。更严重的是阈值滑块 `onChanged` 每次变化 → `updateThreshold` 新建 `EpaperTransformation`（缓存 key 变）→ `notifyItemRangeChanged` → **必然**重新解码并跑完整页循环，拖动即连续多轮。对比同域 `GrayscaleTransformation.kt:26-39` 用 `canvas.drawBitmap + ColorMatrixColorFilter` 一次原生绘制完成，无数组、无 Java 循环。
- **收益**：去掉全量 `IntArray` 与 Java 循环后内存峰值降约 3×，单页 CPU 从 O(W×H) Java 循环降为一次原生绘制（**10~100×，待运行态验证**）。
- **风险**：硬阈值二值化无法用线性 `ColorMatrix` 精确表达，需 LUT / 分段 / 原生 kernel，可能与现有输出逐像素有差异；降 override 后二值化边缘变粗，需与 P0-05 联动校准；横屏 `FIT_CENTER` 的 `outWidth/outHeight` 不同，缓存 key 必须继续含尺寸与 threshold。
- **改法**：① 短期分块：复用 `IntArray(256 * outWidth)`，每次 `getPixels`/`setPixels` 256 行，`Color.red(pixel)` 换 `(pixel shr 16) and 0xFF`；② 中期改 RenderEffect/Toolkit 原生阈值化或 `ColorMatrix` + LUT 一次 `canvas.drawBitmap`；③ `MangaEpaperDialog.onChanged` 加 150ms 防抖，`updateThreshold` 只在停止拖动后触发一次。
- **验证**：Method Tracing 测 `transform()` wall time；Allocation Tracker 过滤 `int[]` 与 `Bitmap` 统计拖动期间分配；FrameTimeline 统计 jank；逐像素 diff 确认二值化输出与旧实现一致。

---

## 四、P1 发现（33 条）

> 格式说明：每条保留可执行级六要素（位置 / 机理与证据 / 收益 / 风险 / 改法 / 验证），证据代码块已在各子代理原始报告中给出并经抽查复核，此处收敛为关键行号与要点以便通读。

### P1-01 [T1] 分页排版逐字符测量无缓存，整段/逐行重复构造 String 与宽度列表
- **位置**：`ui/book/read/page/provider/TextChapterLayout.kt:421-429, 465-471, 729-735, 809-831`；`TextMeasure.kt:8-23, 132-141`
- **机理/证据**：每段落先 `getTextWidthsCompat(text, widthsArray)` 做一次 O(L) native 字宽测量；`useZhLayout` 时 `measureTextSplit(text, ...)` 生成整段 `words/widths`（每 cluster 一次 `substring`），断行后 `:471` 对每行又生成第二份逐字符 String，最终变成 `TextColumn(charData = char)`。N 字章节 = N 次 JNI 测量 + 2N 次 substring + 2N 个 String。`ReadBook.kt:71-73` 常驻 prev/cur/next 三章，5 万字/章约 30 万短命对象。**仓库内 `TextMeasure` 已实现 per-codepoint 宽度缓存（ASCII 数组 + 中文公共字宽 + `SparseArray` + `setPaint/invalidate`），但 Grep 全 `app/src` 仅命中其定义，主路径完全没接入**。与已修复的搜索态缓存不同（排版态测量，位置与数据结构均不同）。
- **收益**：整段 `words/widths` 用 `subList` 供每行复用 → substring 减半；接入 `TextMeasure` → 常见中文/ASCII 跳过 N 次 JNI。大章排版 CPU 与分配数显著下降（**待运行态验证**）。
- **风险**：`getTextWidths` 的 advance 与 `measureText` 对连字、组合字符、emoji、标点压缩不一致；`letterSpacing/textSize/typeface/字体文件/简繁转换` 均改变字宽，缓存必须绑定 paint 版本；`subList` 复用要求行边界不切断 cluster，否则破坏长按选字、搜索跳转、朗读高亮坐标。
- **改法**：① `ChapterProvider` 持有 `TextMeasure(contentPaint)`，`upStyle()`（`:854-883`）末尾 `measure.setPaint(...)` 触发失效；② `setTypeText` 整段只测一次，产出 `segWords/segWidths` 与 `clusterStartOfChar: IntArray`，`ZhLayout` 用整段数据断行，for 每行改 `segWords.subList(clusterStartOfChar[lineStart], clusterStartOfChar[lineEnd])`，删掉 `:471` 的第二次 `measureTextSplit`；③ `StaticLayout` 分支同样处理；缓存实例与 `ChapterProvider` 同生命周期，禁止按章新建。
- **验证**：微基准对 5 万字中文段落测 `Debug.getThreadCpuTimeNanos()` 与分配数；Profiler 对比 `getTextWidths` CPU 占比与 GC 次数；回归中英混排/emoji/组合音标/自定义字体/两端对齐/标点禁则/选字坐标/搜索跳转/朗读高亮。

### P1-02 [T1] 配置与尺寸变更一律走 `UP_CONFIG=5`，3 章全量重读 + 全文处理 + 全章重排
- **位置**：`ui/book/read/ReadBookActivity.kt:1645-1658`；`model/ReadBook.kt:534-543, 566-594, 690-716`；`config/ReadStyleDialog.kt:147-162`；`page/provider/ChapterProvider.kt:981-986`
- **机理/证据**：字号/行距/缩进/边距/字体/双页/简繁/替换规则，以及旋转分屏 `onSizeChanged`，全部收敛到 `UP_CONFIG` 的 `5` → 无条件 `loadContent(false)` → 当前+前+后 **3 章**，每章各做 DAO 查询 + `BookHelp.getContent` 读盘 + `ContentProcessor.getContent`（全文替换/简繁/分段，O(章字数)）+ `getTextChapterAsync`（全章重排）。`ReadBook` 中不存在以「内容 hash + paint 参数 + viewWidth + 配置版本」为 key 的复用，也无「只重排当前章」的增量路径。`DetailSeekBar.onChanged` 只在 `onStopTrackingTouch` 触发（已避免拖动风暴），但连点 ±、旋转仍连续触发；`loadContent` 外层 `Coroutine.async` 未保存 Job，`:704` 只 cancel 排版 job，配置连发时已发出的 IO/全文处理无法取消（**待运行态验证**）。
- **收益**：加签名缓存后重复/回退设置与旋转回原尺寸可 O(1) 复用；内容 hash 未变则复用 `BookContent`，省掉 3 次全文处理与 2/3 章重排，CPU/IO 约降 2/3。
- **风险**：排版结果与 `textSize/letterSpacing/typeface/padding/visibleWidth/useZhLayout/paragraphIndent/textFullJustify/titleMode/简繁/替换规则/内容 hash` 全部绑定，签名漏项即页码错乱、进度/书签/搜索定位偏移；复用旧 `TextChapter` 需重置 `isCompleted`/`canvasRecorder` 并跳过 channel 消费分支；`curChapterLoadingLock` 与 `chapterLoadingJobs` 取消时序不能变。
- **改法**：① `ChapterProvider` 增 `layoutVersion`，`upStyle()/upLayout()` 内 `++`；`TextChapter` 增 `signature = contentHash + layoutVersion + viewSize + chapterIndex + ruleVersion`；② `ReadBook` 增 `LruCache<String, TextChapter>(3)`，`contentLoadFinish` 先查缓存，命中走不消费 channel 的分支；③ `ContentProcessor.getContent` 结果按「内容 hash + 替换规则版本」缓存；④ `UP_CONFIG` 细分：`BgTextConfigDialog.kt:209` 已示范纯视觉项只发 `[2,6,9,11]`，把其余对齐，`5` 拆为「重排当前章」+「相邻章延迟到 Idle」；⑤ 外层 `async` 存入 `chapterLoadingJobs` 或在 IO 前后加 `ensureActive()`。
- **验证**：5 万字/章连续改字号 10 次，埋点计数 `getContent` 与 `getTextChapterAsync`，命中缓存后重排次数应为 0；Perfetto 打 trace section；回归改字号/字体/边距/简繁/替换规则/旋转/分屏后逐项核对页码、进度、书签、搜索跳转、朗读高亮、选字坐标。

### P1-03 [T1] 每翻一页固定 2 次数据库写 + 预下载任务/备份协程反复取消重建
- **位置**：`page/provider/TextPageFactory.kt:43-57`；`model/ReadBook.kt:430-435, 473-487, 285-295, 903-925, 930-959`；`ReadBookActivity.kt:1057-1066, 1573-1584`
- **机理/证据**：`moveToNext/Prev`（滚动模式每跨一页同样进入）→ `setPageIndex` → `saveRead(true)`（1 次 `bookDao.update`）+ `curPageChanged` → `upReadTime()`（1 次 `readRecordDao.insert`，`enableReadRecord` 默认 true）+ `preDownload()`（cancel 旧 `preDownloadTask`、新建 `launch(IO)` 遍历约 14 章做文件检查）+ `callBack.pageChanged()` → `ReadBookActivity.pageChanged()`（`startBackupJob()` cancel 并重建一个 `delay(300000)` 协程）+ 4 页预渲染 + 3 次 invalidate。**每页固定 2 次 Room 写事务、约 3 个协程创建/取消、14 次缓存文件检查**，与翻页次数线性；快速滚动/自动翻页可达 10+ 次/秒。`preDownloadTask`/`backupJob` 是「取消再建」而非「更新时间戳」，几乎每次都被自己作废。
- **收益**：每页 DB 写 2 次 → 0 次；翻 1000 页省约 2000 次事务与约 3000 个协程，快速滚动时 IO 队列、GC 与掉帧同步下降。
- **风险**：进度持久化延迟影响强杀/崩溃后的恢复；预下载降频可能使下一章未及时缓存（但 `loadContent` 本身会加载相邻章，影响有限）。必须保留跨章、`onPause/onStop`、`setProgress`、`openChapter` 立即落盘。
- **改法**：① `ReadBook` 增 `lastPersistTime` + `progressDirty`，`saveRead()/upReadTime()` 改为「未到 30s 只置脏标记」，提供 `flushProgress()` 把 `readTime` 累加与 `bookDao.update` 合并为一次 `runInTransaction`；② `preDownload()` 开头加「同章且间隔 <60s 直接 return」；③ `startBackupJob()` 保留单 Job + `nextBackupAt` 判断，或改 `handler.removeCallbacks + postDelayed` 单 Runnable；④ `pageChanged()` 的 `upSeekBarProgress()` 复用 `ReadBookActivity.kt:245-250` 的 `upSeekBarThrottle`。
- **验证**：自动翻页 1000 页，统计 `bookDao.update`/`readRecordDao.insert` 次数（改后应≈暂停时各 1 次）；Perfetto 看 SQLite 与渲染线程唤醒；`dumpsys gfxinfo framestats` 对比快速滚动掉帧；回归强杀后进度恢复、跨章跳转、云同步、朗读、自动翻页。

### P1-04 [T2] 搜索侧为拿到一个连续字符串，走完整个排版流水线再 `toString()`
- **位置**：`SearchContentViewModel.kt:83-85`；`help/book/ContentProcessor.kt:152-155, 205-209`；`help/book/BookContent.kt:12-14`
- **机理/证据**：搜索只需要 `mContent: String` 做 `indexOf`，却调用面向**阅读排版**的 `ContentProcessor.getContent`：整章拆成 `ArrayList<String>`（每段再拼 `paragraphIndent` 生成新 String）→ `BookContent` → `joinToString("\n")` 拼回整章。单章同时存在原文、多次变换的中间整章 String、`contents` 的 N 个段落 String、最终整章 String。`SearchOOMReproTest.kt:196-220` 已实测约 **5.6× 原始字节**累计分配，专项只加了 `largeHeap` 与 `MAX_RESULT_TOTAL` 兜底，**副本来源未消除**，故不是重复已修项。
- **收益**：省掉 `textList`（N 个段落对象）与最后一次整章副本，累计分配倍数从 ~5.6× 降到 ~3×（推算，**待运行态验证**）。
- **风险**：**位置口径是最大风险**——`TECH_DOC.md:535` 修的跳转偏移依赖「搜索侧 `includeTitle=true` 的排版文本」与「阅读侧 `textChapter.getContent()`」口径一致；少加标题/缩进/段间 `\n` 会让 `queryIndexInChapter` 系统性错位，等于回退该修复。`useReplace`、简繁、`reSegment` 开关行为必须一致。
- **改法**：把 `getContent` 的变换主体抽成 `private fun buildContentString(...): String`，`getContent` 在其上 `lineSequence()` 生成 `textList`，新增 `getContentText(...)` 直接返回该 String，保证两者字节级一致；搜索侧改调 `getContentText`。
- **验证**：JVM 单测对同一章 `assertEquals(getContent(...).toString(), getContentText(...))`（同时保证跳转语义不变）；复用 `rep3_simulateLoad` 打印 `allocated()` 倍数；在 `rep4` 隐藏标题用例回归跳转位置断言。

### P1-05 [T2] 结果列表滚动时每条 onBind 重新解析 HTML 构建 Spannable，首屏全量刷新
- **位置**：`ui/book/searchContent/SearchContentAdapter.kt:30-36`；`SearchResult.kt:47-56`；`base/adapter/RecyclerAdapter.kt:96-105`；`SearchContentActivity.kt:219-224`
- **机理/证据**：`getHtmlCompat` 每次 2 次 `substring` + 4~5 次 `append` 拼 HTML + `HtmlCompat.fromHtml`（解析、Spannable、span 分配）。ViewHolder 复用使 fling 时每个新上屏 item 都重跑；20000 条结果快速滚动累计上万次 `fromHtml`。`RecyclerAdapter.kt:383-393` 的 `onBindViewHolder` 还每次新建点击监听器。首屏 `adapter.setItems(results)` 走无 DiffUtil 重载 → `notifyDataSetChanged()`；`:223` 缓存章节名就绪后又对 `0..itemCount` 全量 `notifyItemRangeChanged`。项目已提供带 `DiffUtil.ItemCallback` 的 `setItems` 重载（`:110-180`）却未用；`SearchResult.kt:49-53` 把正文直接拼进 HTML 未转义，含 `<`/`&` 时产生错误 span（附带正确性缺陷）。
- **收益**：onBind 从「HTML 解析 + 多次分配」降为一次 `setText`，fling 帧耗时与分配量显著下降（**待运行态验证**）。
- **风险**：主题色/夜间/墨水屏切换后缓存必须失效；`SearchResult` 是 `data class`，新增缓存字段会进入 `equals/hashCode/copy`；改 `SpannableString` 会改变「正文里的 `<` 被当标签」的既有行为（实为修正，需回归）；启用 DiffUtil 需稳定 `areItemsTheSame`。
- **改法**：① 在 `SearchResult` 加不参与 `equals` 的缓存（类体外 / `@Transient` / 伴生映射），key 含 `textColor + accentColor + isEInkMode`，或 Adapter 内 `LruCache<Int, Spanned>`；② 用 `SpannableString` + `ForegroundColorSpan`/`UnderlineSpan`/`StyleSpan` 直接构建，去掉 `fromHtml` 与转义问题；③ `SearchContentActivity.kt:266` 改用 `setItems(results, SearchResultDiffCallback)`，`setHasStableIds(true)` 并实现 `getItemId`；④ `convert` 里 `isDur` 的 `callback.durChapterIndex()` 移入 `payloads.isEmpty()` 分支。
- **验证**：CPU Profiler / Perfetto 录一次从顶到底的 fling，统计 `onBindViewHolder` 与 `fromHtml` 调用次数、Allocations 与掉帧；Systrace 看 `RV OnBindView` 段耗时；用含 `<b>`、`&` 的 `resultText` 做显示回归。

### P1-06 [T2] 每次切换上/下一条结果都重建整章排版文本，并可能从头全章 `indexOf` 兜底
- **位置**：`ui/book/read/SearchMenu.kt:149-155`；`ReadBookActivity.kt:1524-1528`；`page/entities/TextChapter.kt:153-159`；`ReadBookViewModel.kt:450-455, 464-472`
- **机理/证据**：`fabLeft/fabRight/上下箭头`（`SearchMenu.kt:149-179` 共 4 处）每次点击都经 `navigateToSearch → jumpToPosition → searchResultPositions`。`TextChapter.getContent()` 无缓存，每次 `new StringBuilder` 遍历所有 pages 拼一份**整章新 String**；隐藏标题/简繁/替换规则场景下 `validAtPosition` 必然为 false，于是每次进 `:465` 的兜底，从章首 `indexOf` 数到 `resultCountWithinChapter`，等于重扫整章。连点 100 次「下一条」= 100 份整章 String + 最多 100 次 O(n) 扫描。**与已修复项的区别**：专项修的是「跳转定位偏移」这一正确性维度，本条针对同一段校正逻辑被反复执行的性能维度，改法必须保留其校正语义。
- **收益**：整章文本与该章命中位置在排版不变期间缓存，单次切换由 O(n) 降为 O(1) 查表，连点场景分配量降 1~2 个数量级。
- **风险**：章节重排版（字号/边距/横竖屏）、替换规则变更、简繁切换、章节切换后缓存必须立即失效，否则**重现跳转偏移 bug**；`resultCountWithinChapter` 是「章内序号」，命中位置数组须与其严格对齐（与 P0-02 改造统一口径）。
- **改法**：① `TextChapter` 增 `private var cachedContent: String?`，`getContent()` 命中直接返回，在排版重建/`pages` 变更入口置空；② `searchResultPositions` 增可选 `positionsInChapter: IntArray?`（由搜索侧一次 `searchPosition` 得到），有值时 `contentPosition = positionsInChapter[resultCountWithinChapter]`，跳过 `getContent()` 与兜底；无值时保留现有校正逻辑。
- **验证**：`SearchOOMReproTest` 加 `rep8_跳转切换`，100 次 `navigateToSearch` 循环统计 `getContent()` 调用次数（改前 100 / 改后 1）与 `allocated()`；用 `rep4` 隐藏标题断言逐条核对 `contentPosition` 与改前完全一致。

### P1-07 [T3] `onBindViewHolder` 内主线程同步 DAO 查询（书架 / 书籍管理 / 详情）
- **位置**：`style1/books/BooksAdapterList.kt:36-44, 62-69`；`style2/BooksAdapterList.kt:52-58, 88-95`；`ui/book/manage/BookAdapter.kt:52-58, 181-187`；`ui/book/info/BookInfoActivity.kt:463-470`；`data/dao/BookGroupDao.kt:73-77`；`BookTagDao.kt:24-28`
- **机理/证据**：`getGroupNames(id: Long)` / `getTagNames(ids: Long)` 是**非 suspend** 的 `@Query` 同步方法，Room 直接在调用线程执行 SQL + 遍历 Cursor + 构造 `List<String>`。它们位于 `convert`/`onBind`（主线程），且 style1 的 `"refresh"/"group"/"tags"` payload 分支与 style2 对应分支重复查。滚动一屏 8~15 个 item，每个全量 bind 各 2 次 SQL（`joinToString` 再分配字符串），快速滚动一屏约 30 次主线程 SQLite。`BookAdapter.getGroupName`（`:173-179`）走内存遍历但也分配 `arrayListOf` + `joinToString`；`BookInfoActivity.upTags` 由 `bookData.observe` 主线程回调触发。
- **收益**：每个 item 的 2 次 SQL + 拼接降为 0；1000 本一次全量刷新时 SQL 从 2000 次降到 0 次（**待运行态验证**）。
- **风险**：分组名/标签名由 Long 位掩码展开，缓存必须在分组/标签增删改名时失效；`BookInfoActivity` 每次 `showBook` 可能带不同 `tags`，key 需覆盖全部位组合；列表与详情需共享同一失效源；主题色缓存需随深浅主题切换失效。
- **改法**：① Fragment/Activity 作用域在 IO 线程一次性预取 `bookGroupDao.all` 与标签表，`associate { it.groupId to it.groupName }`，随 `bookGroupDao.show` 的 LiveData 一起失效；② bind 改纯内存位运算 `expand(mask, table, sep)`；③ 更彻底：把「书名+分组名+标签名」预映射进 `BookUi`，让 `convert` 完全无 IO；④ `BookInfoActivity.upTags` 改走 `BookInfoViewModel.loadGroup` 同款 `execute`（`Dispatchers.IO`）或复用缓存；⑤ `BookAdapter.kt:53` 的 `context.backgroundColor` 提升到 Adapter 构造时求一次。
- **验证**：StrictMode `detectCustomSlowCalls` + `Trace.beginSection` 包住 DAO，Systrace 确认主线程不再出现 SQLite 段；改名一个分组后滚动断言显示新名（验证失效）；Perfetto 对比 `onBindViewHolder` 平均耗时与 janky frames。

### P1-08 [T3] `CoverImageView`：每次 bind 重发 Glide 请求、强制 invalidate，onDraw 逐字符求主题色
- **位置**：`ui/widget/image/CoverImageView.kt:201-205, 218-223, 105-113, 119-128`；`lib/theme/ThemeStore.kt:219-226`；`lib/theme/ThemeUtils.kt:13-21`；对照 `api/controller/BookController.kt:104-107`
- **机理/证据**：`load()` 在**每次** `onBindViewHolder` 被调用，无条件 `defaultCover = true; invalidate()`，把刚加载好的封面切回默认封面并强制重绘；每次 `new RequestOptions()`、重建 `RequestBuilder` 并 `into(this)`，无 `override`/`dontAnimate`（项目自身生成封面时用了 `.override(84, 112)`）。`defaultCover` 时 `onDraw` 走 `drawNameAuthor`：`name?.toStringArray()` 每次分配 `Array<String>` + 逐字符 substring，然后**每个字符**访问 `context.accentColor` → `ThemeStore.accentColor` → `prefs.getInt` + Kotlin 默认参数 `ThemeUtils.resolveColor(...)`（`obtainStyledAttributes` + `Color.parseColor` 每字符各一次）+ 2 次 `canvas.drawText`。书名 10~20 字 + 作者 4~8 字，单个封面一次 onDraw 约 30~55 次 drawText 与同量级主题色求值；一屏 12 个封面 → 数百次/帧。**与已修复项的区别**：`AI_HANDOFF.md:103` 修的是 `TagSelectDialog` 的 3 个 Drawable；本条是书架封面 `onDraw` 热路径（Color/Paint vs Drawable，每帧 vs 对话框生命周期）。Glide 是否真的全尺寸解码受 `ViewTarget` 测量影响，不作主要依据。
- **收益**：去掉每字符 SharedPreferences + TypedArray + `Color.parseColor`（12 封面 × 30 字符 ≈ 360 次/帧 → 0，推算）；去掉每次 bind 的 invalidate 与重复 RequestBuilder 分配；配合 `override` 收敛位图内存。
- **风险**：`defaultCover` 与 `glideListener`（`:164-188`）共同控制「失败/未完成才画书名作者」，改为 path 变化才 invalidate 时需保证「同封面不同书名」仍刷新文字；加 `override` 会改变磁盘/内存缓存 key，首次重新解码全部封面；主题色缓存需处理深浅主题切换。
- **改法**：① `load()` 开头以 `(path, name, author)` 短路，`return` 前不 rebuild 请求；把 `accent = context.accentColor`、`nameChars/authorChars = n?.toStringArray()` 缓存为字段；② `drawNameAuthor` 用字段 `accent` 与 `nameChars`，`Color.WHITE` 提到循环外；③ `load()` 末尾加 `.override(coverWidthPx, coverHeightPx).dontAnimate()`，或在 `LegadoGlideModule.applyOptions`（`:41-50`）统一设默认封面尺寸；④ 保持 `filletPath` 在 `onLayout` 一次构建（这点是做对的，别改）。
- **验证**：GPU 过度绘制 + `Profile HWUI rendering` 对比滚动 Draw/Prepare 耗时；Allocations 追踪 `TypedArray`/`String.substring`/`RequestOptions`；在 `ThemeStore.accentColor` 打点验证一帧调用数从数百降到 0/1；回归深浅主题、加载失败回退、同名不同封面/同封面不同书名。

### P1-09 [T3] 章节目录 Adapter：每次 bind 新建 background Drawable 并重复 `setImageResource`
- **位置**：`ui/book/toc/ChapterListAdapter.kt:130-144, 190-198`；`lib/theme/ThemeUtils.kt:36-43`；`ui/book/toc/ChapterListFragment.kt:157-159`
- **机理/证据**：目录是项目最大 RecyclerView 之一（3000~10000 章）。`convert` 全量 bind 对每个普通章节调 `ThemeUtils.resolveDrawable(...)` → `obtainStyledAttributes` + `getDrawable(0)` 新建一个 `RippleDrawable`/`StateListDrawable`；`upHasCache` 在全量与 payload 分支都执行（`:168`、`:171`），每次至少 1 次 `setImageResource`（decode drawable + 置换），`isDur` 时同帧连续 2 次。`ChapterListFragment.kt:158` 的 `notifyItemRangeChanged(0, itemCount)` 带空 payload 触发全表全量 bind，10000 章时约 10000 次 TypedArray + 10000~20000 次 drawable decode（推算）。
- **收益**：每次 bind 的 1 次 TypedArray + 1 个 Drawable 分配 + 1~2 次 decode 降为 0。
- **风险**：`selectableItemBackground` 是带 pressed 状态的 Drawable，**不能单例共享给多个 View**（状态会串），需每个 ViewHolder 各缓存一份；卷名背景与普通背景需互斥切换；`getCompatColor` 随主题变化需失效；`upAdapter()` 改 payload 后必须保证所有可见字段被刷新。
- **改法**：① ViewHolder 内缓存 `normalBg = resolveDrawable(...)` 与 `volumeBg = ColorDrawable(...)`，`convert` 直接赋值；② `upHasCache` 先算目标 resId 再比较 `ivChecked.tag`，相同则跳过；③ `accentColor`/`primaryText`/`btn_bg_press` 在 Adapter 构造时求一次；`item.getFileName()` 结果缓存或提前写入 `cacheFileNames` 的 Set；④ `ChapterListFragment.upAdapter()` 改带 payload 的定向刷新或只刷可见区间。
- **验证**：Allocations 过滤 `RippleDrawable`/`TypedArray`，滚动 200 章对比；回归点击涟漪、卷名高亮、当前章勾、缓存云图标在复用后不串状态、深浅主题切换。

### P1-10 [T3] 目录页 `upDisplayTitles` 对全部章节逐条 post 主线程 Runnable
- **位置**：`ui/book/toc/ChapterListAdapter.kt:73-109, 82-91, 94-103`；`ChapterListFragment.kt:140-148`；`data/entities/BookChapter.kt:112-120`
- **机理/证据**：`onListChanged()` → `upDisplayTitles(scrollPos)` 起**两个并发 launch** 向 `items.size` 与 `0` 遍历（合起来覆盖全部 N 章，重叠由 `displayTitleMap` 去重），每个未缓存章节执行一次 `getDisplayTitle(replaceRules, useReplace)`（`rnRegex` + 简繁 + 逐条替换规则正则 `replace`，可能带超时），然后 `handler.post { notifyItemChanged(i, true) }` 投**一个 Runnable**。N=5000 → 5000 个主线程消息 + 5000 次 adapter 通知。配合 `ChapterListFragment.kt:96` 的 `notifyItemRangeChanged(0, itemCount, true)` 与 `:158` 全表刷新，打开大目录时主线程被连续刷满；`clearDisplayTitle()`（`:152-155`）清空 map 后再跑一遍全量。
- **收益**：O(N) 个主线程 Runnable 降为 O(可见项数) 或 0（5000 章时 5000 → ~15，推算）。
- **风险**：改成按需后若直接在 `onBind` 调 `getDisplayTitle` 会把正则替换搬到主线程，反而更糟；必须保证计算在 IO/Default 且异步回填；替换规则变更、`tocUiUseReplace` 切换时缓存需整体失效（现有 `clearDisplayTitle()` 即此语义）。
- **改法**：① 只计算当前可见区间（`firstVisible-2 .. lastVisible+2`），在 `OnScrollListener.onScrolled` 里增量计算（带 debounce）；② 一次协程算出 `List<Pair<Int,String>>`，用**一个** Runnable 统一 `notifyItemRangeChanged(first, count, payload)`；③ 更彻底：把 displayTitle 作为预计算字段写进 UI Model，`ChapterListFragment.upChapterList()`（`:120-133`）已在 IO 查 DB，可在同一处完成转换，`convert` 只读字段；④ `clearDisplayTitle()` 后只重算可见区间。
- **验证**：造 5000 章目录，统计 `handler.post` 次数与「打开目录到首帧可交互」时间；Perfetto 看主线程 Runnable 密度；对比改前/改后 `notifyItemChanged` 次数；回归开启「目录使用替换规则」「简繁转换」后滚动到任意位置标题正确。

### P1-11 [T3] 批量更新目录：每本书 2 次 `UP_BOOKSHELF` 事件 + Adapter 全表线性查找
- **位置**：`ui/main/MainViewModel.kt:145-152`；`style1/books/BaseBooksAdapter.kt:87-94`；`style2/BaseBooksAdapter.kt:118-127`；`BooksFragment.kt:284-286`；`BookshelfFragment2.kt:277-279`
- **机理/证据**：`startUpTocJob` 用 `onEachParallel(threadCount)` 并发更新目录，**每本书开始和结束各 post 一次** `UP_BOOKSHELF`（`:147, :151`）。观察者调 `notification(bookUrl)`，两个 Adapter 都从头遍历列表找 `bookUrl`（`getItems().forEachIndexed` / `for (i in 0 until itemCount)`），O(N)。批量更新 M 本、书架 N 本时总比较约 `M·N`（N=2000、M=1000 约 2×10⁶ 次字符串比较，推算），且每次命中触发一次 bind（含 P1-07 的主线程 DAO 查询与 P1-08 的 Glide 重建）。与 P0-01 叠加：一次批量更新同时产生全量 Flow 重算 + 逐本线性查找 + 逐本局部刷新。
- **收益**：定位从 O(N) 降到 O(1)；N=2000、M=1000 时比较次数从 ~2×10⁶ 降到 ~2×10³（仅建索引，推算）。
- **风险**：索引必须在 `submitList`/`setItems` 后重建，否则 DiffUtil 移动 item 后位置失效（`keepScrollPosition` + `AsyncListDiffer` 会改位置）；style2 列表混合 `BookGroup` 与 `Book`，索引只应收录 `Book`；合并刷新可能让 loading 旋转动画延迟出现；去掉 postEvent 会影响 `isUpdate(bookUrl)` 驱动的 loading 态。
- **改法**：① Adapter 内维护 `Map<String, Int>`，在 `onCurrentListChanged()`/`AsyncListDiffer.addListListener` 一次重建，`notification` 改 `index[bookUrl]?.let { notifyItemChanged(it, payload) }`；② 更优：`MainViewModel` 用 `StateFlow<Set<String>>` 暴露「正在更新的 bookUrl 集合」，Fragment `collect` 后一次性刷新可见区间；③ 合并每本书的两次事件为一次「状态变化」或加 100ms 去抖。
- **验证**：在 `notification` 打点统计调用次数与遍历步数，批量更新 500 本对比；回归批量更新期间滚动、分组切换、书籍移入/移出分组后角标与 loading 状态、索引在 diff 移动后不误导刷新。

### P1-12 [T4] 大目录 `formatJs` 逐章重新编译脚本并重建整套标准对象
- **位置**：`model/webBook/BookChapterList.kt:134-152`（已抽查核对）；`modules/rhino/.../AbstractScriptEngine.kt:89-91`；`RhinoScriptEngine.kt:103-105, 261-269`
- **机理/证据**：`formatJs` 是书源「目录标题格式化」规则，配置后对**每一章**执行一次：`eval(String, ScriptBindings)` → `getRuntimeScope(bindings)`（每次 `cx.initStandardObjects()` 重建 Object/Array/String/Number/Date/RegExp 全部内置对象与原型）→ `evaluateReader`（每次重新 parse+compile）。N 章 = N 次编译 + N 次标准对象初始化，脚本内容全程不变。对比 `AnalyzeRule.kt:801-810` 的 `compileScriptCache` 走 `RhinoCompiledScript.kt:68` 的 `script.exec(cx, scope)` 跳过编译。`ScriptBindings.kt:10-17` 已有 companion `lazy topLevelScope` 共享标准原型，但被 `RhinoScriptEngine.kt:264` 的 `bindings.prototype = cx.initStandardObjects()` 覆盖，形同虚设。单次耗时**待运行态验证**。
- **收益**：目录解析（刷新/首次加载大书）从 O(N) 次编译降到 O(1) 次编译 + N 次 exec；N=3000 时是 3000 → 1。
- **风险**：**作用域污染**——复用 Scope 时不能把含 `chapter`/`title`/`index` 的 `bindings` 共享，否则跨章节/跨书源串扰；书源 JS 可能依赖「每次求值都是全新全局对象」的副作用；`Context.enter().use {}` 只包外层，改法不能破坏 Context 生命周期。
- **改法**：循环外 `val script = RhinoScriptEngine.compile(formatJs)`，循环内每次仍新建 `ScriptBindings()`（或复用但逐章重置三个键），`eval` 换 `script.eval(bindings, null)`；更彻底：把 `getRuntimeScope(bindings)` 改为 `if (bindings.prototype == null) bindings.prototype = cx.initStandardObjects()`，让 `ScriptBindings.topLevelScope` 生效。
- **验证**：在 `compile` 与 `initStandardObjects` 加计数埋点，3000 章目录单测断言「编译次数 == 1、标准对象初始化 == 1」；CPU Profiler 对比 `evaluateReader` 与 `initStandardObjects` self time；比对 500/3000/10000 章解析耗时曲线应从近似线性放大变为平缓。

### P1-13 [T4] `AnalyzeUrl.evalJS` 无脚本缓存、无 Scope 缓存，每个请求重复编译 JS
- **位置**：`model/analyzeRule/AnalyzeUrl.kt:348-370`；`AnalyzeRule.kt:801-810`；`model/SharedJsScope.kt:30-36`；`model/webBook/WebBook.kt:178-181`
- **机理/证据**：`AnalyzeUrl` 每次请求都新建实例，`WebBook.kt:73,123,180,256,341` 的 `loginCheckJs` 对搜索/发现/详情/目录/正文**每次请求**各调一次 `evalJS`。与 `AnalyzeRule.evalJS` 不同，这里没有 `scriptCache`；当书源 `jsLib` 为空时 `getShareScope` 返回 null（`:31-32`），于是每次求值都 `getRuntimeScope(bindings)` → `initStandardObjects()` + `evaluateReader` 重新编译。URL 规则里的 `<js></js>`、`{{js}}`、`@js`、`loginCheckJs` 全部命中。M 次请求 = M 次编译 + M 次标准对象初始化。「多数书源 jsLib 为空」的比例**待运行态验证**，但代码路径不依赖比例即成立。
- **收益**：消除高频路径重复编译；批量下载 100 章即省 100 次编译与 100 次标准对象创建，对固定 `loginCheckJs` 收益最稳定。
- **风险**：与 P1-12 相同的作用域污染问题；`jsStr` 可能含 `java.put`、依赖全新全局对象、或书源调试期热更新脚本，缓存键必须用完整脚本文本并带容量上限；`loginCheckJs` 依赖返回 `StrResponse`，改 `CompiledScript.eval` 返回值语义需回归。
- **改法**：给 `AnalyzeUrl` 增加带上限的全局 `LruCache<String, CompiledScript>`（实例级 map 无效，因为对象短生命周期），`evalJS` 改 `compile(jsStr).eval(scope, coroutineContext)`；Scope 分支改为不覆盖已有 prototype，让无 jsLib 的书源也能复用标准原型；可与 `AnalyzeRule` 抽公共 `compileScriptCache`。
- **验证**：单测统计一次「搜索 + 100 章正文」流程中 `compile` 调用次数（改后应等于不同 JS 文本数）；Profiler 对比 `evaluateReader` 累计耗时；回归 `loginCheckJs` 返回值与书源调试「JS 修改即时生效」（缓存需按脚本内容失效）。

### P1-14 [T4] 大列表结果去重用 `List.contains`，退化成 O(N²) 字符串比较
- **位置**：`model/analyzeRule/AnalyzeByJSoup.kt:270-277`；`AnalyzeRule.kt:230-240`
- **机理/证据**：`textS`/`urlList` 都是 `ArrayList`，`contains` 线性扫描。一条规则一次性产出 N 个结果时（`@css:... a@href` 取全量章节链接、`getStringList(nextTocUrl, isUrl=true)` 取全部分页链接、`BookInfo.kt:158` 的 `downloadUrls`），第 i 项做 i-1 次 `String.equals`，共 N(N-1)/2 次。N=3000 → 约 4.5×10⁶ 次比较；N=10000 → 5×10⁷ 次。同项目 `BookChapterList.kt:124` 与 `BookList.kt:142` 已用 `LinkedHashSet` 做 O(N) 去重，此处是遗漏。实际命中率取决于书源规则形态（**待运行态验证**）。
- **收益**：复杂度 O(N²)→O(N)，N=3000 时减少约 450 万次比较。
- **风险**：必须保持「保留首次出现顺序 + 过滤空串」语义，直接换 `HashSet` 会丢顺序，影响目录/章节顺序及 `BookChapterList.kt:119-128` 的 `reverse` 与 index 分配；`AnalyzeRule` 的 `isUrl` 分支需基于绝对 URL 去重而非原始 url。
- **改法**：`AnalyzeByJSoup.getResultLast` 分支用 `val seen = HashSet<String>()` + `if (url.isBlank() || !seen.add(url)) continue`；`AnalyzeRule.getStringList` 的 `isUrl` 分支用 `LinkedHashSet<String>` 累积后 `ArrayList(urlList)`，保持返回类型与顺序。
- **验证**：构造 5000 条重复/不重复混合 href 微基准，断言改前 O(N²) 增长、改后线性；书源规则 golden 用例比对输出列表顺序与去重结果完全一致；Profiler 确认 `ArrayList.contains` self time 消失。

### P1-15 [T4] 大目录逐元素 `setContent` 触发全量 `toString` 并清空解析器缓存
- **位置**：`AnalyzeRule.kt:84-95`；`BookChapterList.kt:217-223`；`BookList.kt:216-217`
- **机理/证据**：`setContent` 无条件执行 `content.toString().isJson()`；对 jsoup `Element` 而言 `toString()` 会序列化整个子树为 HTML，对 Map 会序列化 JSON，而 `isJson()` 只需首尾字符（`StringExtensions.kt:46-54`）。N 章 × 每元素 ~1KB → 数 MB 短命 String。同时 `:92-94` 每元素清空三种解析器缓存，导致每个元素都重新 `AnalyzeByJSoup`/`AnalyzeByXPath`/`AnalyzeByJSonPath`（各含一次 `JXDocument.create`/`Jsoup.parse`）。
- **收益**：大目录解析去掉 N 次全量序列化与 N 次解析器重建，减少数 MB 级临时分配与 Young GC。
- **风险**：`isJSON` 决定 `SourceRule` 默认 Mode 推断（`AnalyzeRule.kt:568`），延迟/跳过判定会改变书源规则解析结果，兼容性风险高，**不能简单删除**；解析器缓存与 `content` 引用绑定，不能跨元素复用结果。
- **改法**：`isJSON` 按类型短路：`is Node -> false`、`is Element/JXNode -> false`、`is String -> it.isJson()`、`is Map/List -> true`，其它才 `toString().isJson()`；或给 `setContent` 增 `knownType/isJsonOverride` 参数，大目录循环传入已知类型；`analyzeByXxx` 的清空保留（语义需要），但可把「元素级解析器」改为按 `content` 引用的 `LruCache`（见 P1-18）。
- **验证**：埋点统计一次大目录解析中 `content.toString()` 调用次数与分配字节；真实书源 golden 用例比对改前改后每章 title/url/tag/isVip 完全一致，特别验证含 `@Json:`、XPath、CSS 混合规则的源。

### P1-16 [T4] 搜索结果合并每书源回调都做 O(M×N) 线性去重与全量排序
- **位置**：`model/webBook/SearchModel.kt:99-107, 116-181`
- **机理/证据**：`mergeItems` 由 `onEach` 在**每个书源**返回结果时调用一次（S 个书源 = S 次）。每次 `ArrayList(searchBooks)` 全量拷贝（`:118`）、遍历分组 O(M)，再对 N 条新结果在 `equalData`/`containsData`/`otherData` 里 `forEach` 线性查找同 name+author（O(M×N)），最后 `sortByDescending` 两次 O(M log M)。累计约 O(S²·N + S·M log M)。S=100、每源 20 条 → 约 2×10⁶ 次字符串比较 + 100 次全量排序；且 `:107` 每次把全量 `searchBooks` 推给 UI。`mergeItems` 内每层循环调 `ensureActive()`（可取消，属正确设计）。
- **收益**：去重改哈希后每次合并 O(M+N)，排序按需/增量；S 越大越明显，UI 降频可降低搜索页卡顿。
- **风险**：必须保留排序语义（精确匹配优先、`origins.size` 降序、`precision` 模式丢弃 otherData）与 `pBook.addOrigin(nBook.origin)` 合并行为；改成「只在搜索结束时合并一次」会破坏「边搜边显示」交互；UI 降频不能影响 `onSearchFinish`/`hasMore` 判定。
- **改法**：`SearchModel` 内维护 `LinkedHashMap<Pair<String,String>, SearchBook>` 索引 + 三个有序分组，去重由 `map[key]` O(1) 完成，`addOrigin` 后原地更新；`sortByDescending` 只在分组内容变化时对新增段排序，或 `onEach` 里节流（每 200ms 或每 N 个源）后再 `callBack.onSearchSuccess`，搜索结束强制刷一次；保留 `ensureActive()` 检查点。
- **验证**：构造 S=50/100/200 × 每源 20 条模拟数据流，测量 `mergeItems` 总耗时与比较次数，验证改后随 S 线性增长；比对改前改后 `searchBooks` 顺序、`origins` 集合、`hasMore` 完全一致；Macrobenchmark 测搜索页首屏与滚动帧率。

### P1-17 [T4] 重试循环未关闭失败响应，泄漏连接/响应体且无退避
- **位置**：`help/http/OkHttpUtils.kt:29-43`（已抽查核对）；`AnalyzeUrl.kt:749-750`
- **机理/证据**：`retry` 来自书源 urlOption，循环 `0..retry` 共 retry+1 次请求。除最后一次外，每次 `!isSuccessful` 的 `response` 在下一次赋值时被丢弃，**没有 `close()`**，其 `ResponseBody` 与底层连接不归还 `ConnectionPool`。网络不稳（正是配置 retry 的场景）时一次请求泄漏 retry 个响应，批量下载章节会累积，最坏耗尽连接池/触发 OkHttp leak 日志与连接重建，反而更慢。循环内无 backoff，失败后立即重试，对服务端与 `ConcurrentRateLimiter` 都是放大压力；`requestBuilder.build()` 也在循环内重复构造。
- **收益**：消除连接泄漏、保证连接复用率；配合退避提升弱网成功率并减少无效请求。
- **风险**：`return response!!` 的语义是「重试耗尽后把最后一个失败响应交给调用方」（`newCallStrResponse` 会读它的 body 生成错误信息），关闭逻辑必须**只关闭被丢弃的中间响应**，绝不能关闭最终返回的那个；加退避会改变书源超时体验（`callTimeout` 60s），需谨慎设上限。
- **改法**：
```kotlin
val request = requestBuilder.build()
for (i in 0..retry) {
    val r = newCall(request).await()
    if (r.isSuccessful) return r
    if (i < retry) r.close() else return r
    delay(minOf(200L shl i, 2000L))
}
```
- **验证**：开启 OkHttp leak 检测日志，mock server 返回 503 + `retry=3`，断言改前 3 条泄漏日志 / 改后 0；用 `dispatcher.runningCallsCount` 验证弱网批量下载连接复用；回归失败响应 body 仍可被 `newCallStrResponse` 读出。

### P1-18 [T4] 链式规则中间结果变化导致 DOM/JSON 解析器被反复重建
- **位置**：`AnalyzeRule.kt:120-157`；`AnalyzeByJSoup.kt:23-30`；`AnalyzeByJSonPath.kt:15-24`；`AnalyzeByXPath.kt:17-24`
- **机理/证据**：`getString/getStringList` 链式求值中（`:200-223, :287-309`），首段 `result == content` 命中缓存；一旦某段返回新 String/List，`o != content` 成立，后续每段都新建 `AnalyzeByJSoup`/`AnalyzeByJSonPath`/`AnalyzeByXPath`。三者构造都是**全量解析**：`Jsoup.parse(doc.toString())`、`JsonPath.parse(json)`、`JXDocument.create(html)`。一条 k 段链式规则最多触发 k-1 次对同一份（或逐步缩小但仍很大的）HTML/JSON 重复解析。对大目录页/大 JSON 目录接口（几 MB）这是最贵的重复劳动之一。`AnalyzeByJSoup.kt:26-27` 对 `Element` 直接返回，故逐元素访问不重复 parse 大文档，主要代价在链式规则把结果降级为 String 的场景。
- **收益**：「每段一次全量 parse」降到「每份内容一次 parse」，大页面/大 JSON 规则求值 CPU 与临时 DOM 分配成倍下降。
- **风险**：缓存必须以 `content` 的**对象引用**为键且随 `setContent` 失效，否则不同内容复用同一 DOM 会串数据；`AnalyzeByJSoup.kt:261` 的 `elements.select("script").remove()` 会改 DOM，复用后规则副作用累积，需评估是否有书源依赖「每段都是干净 DOM」。
- **改法**：三个 `getAnalyzeByXxx(o)` 的缓存从「仅 `o == content`」改为按最近使用的小容量 `LruCache<Any, AnalyzeByXxx>` 或 `lastContent/lastAnalyzer` 双槽，`setContent` 时清空；更进一步让各 Mode 直接接收上游已解析对象（Element/JXNode/ReadContext），避免 `result.toString()` 往返。
- **验证**：在三个 `parse()` 加计数埋点，用含 3~5 段 `&&`/`@css`/`@json` 混合规则的真实书源解析一次大目录，断言改前 N 次全量 parse / 改后每份内容 1 次；Profiler 对比 `Jsoup.parse`/`JsonPath.parse` 耗时；golden 用例比对解析结果逐字段一致。

### P1-19 [T5] 备份/恢复把整张表一次性物化成对象列表；写出虽流式但缩进输出放大 IO
- **位置**：`help/storage/Backup.kt:138-161, 256-270`；`Restore.kt:305-323`；`utils/GsonExtensions.kt:28-40, 97-113, 115-130`；`data/dao/BookDao.kt:135-136`
- **机理/证据**：备份侧实参 `appDb.bookDao.all` 等是 `@get:Query("SELECT * FROM books")` 同步全表查询，先物化整表 `List<Book>` 再传入；写出本身用 `JsonWriter` 逐元素 `toJson`（这点做对了），但**输入侧不是流式**，整表实体对象与 Gson 反射临时结构同时常驻。恢复侧 `Gson.fromJsonArray(InputStream)` 内部是 `fromJson(reader, List<T>)`，一次性把整份 JSON 解析成完整 `List<T>`；`Restore.kt:112` 又 new 一个 `newBooks` 收集几乎同量对象，峰值约 2× 书架对象；`bookSource.json`/`servers.json` 走 `readText()` 全量字符串。`INITIAL_GSON` 启用 `.setPrettyPrinting()` + `writer.setIndent("  ")`，缩进空白使 JSON 体积增大（典型 +15%~40%，推算）。**已核对线程**：`Backup.backupLocked` 用 `withContext(IO)`、`ZipUtils.zipFiles` 也 `withContext(IO)` + 流式 copy，**「zip 在主线程打包」不成立**，故不列为发现。
- **收益**：内存峰值从 O(最大表对象数) 降到 O(1)（逐元素流式）；去掉缩进后 JSON 与 zip 中间文件体积、压缩 CPU 预计降 15%~40%（**待运行态验证**）。
- **风险**：**备份格式兼容是硬约束**——zip 内文件名与数组结构必须与历史备份、WebDAV 云端既有备份完全兼容，去掉 `setIndent` 只改空白是低风险，改成 NDJSON/分片会破坏 `Restore.fileToListT`；`GSON.toJson` 结果还被 `BackupAES` 加密与 `isJsonArray()` 判定消费；`Backup.kt:242-243` 的临时文件清理时机不能提前。
- **改法**：① 低风险第一步：`writeToOutputStream` 去掉 `setIndent("  ")`，另建 `GSON_COMPACT = INITIAL_GSON.newBuilder().disablePrettyPrinting()` 专供备份；② 备份侧 `writeListToJson` 改接收 DAO 分页/游标（`LIMIT/OFFSET` 或 `PagingSource`），在 `beginArray/endArray` 间逐页 `toJson`；③ 恢复侧新增 `Gson.parseJsonArrayStream(inputStream, (T) -> Unit)`，用 `JsonReader` + `TypeAdapter<T>` 逐元素回调，边解析边按批（500 条）`insert(*batch)`，与 P0-03 的批量事务配合；④ `Restore.kt:149,197,210,228` 的 `readText()` 改 `FileInputStream` + `InputStreamReader`。
- **验证**：Memory Profiler 在备份 3000 本 + 1000 书源时采样堆峰值；生成改前/改后备份，逐字节 diff 去空白后应一致，再做「旧 App 恢复新备份 / 新 App 恢复旧备份」双向兼容；对比 `bookshelf.json` 与 `tmp_backup.zip` 大小及压缩耗时；StrictMode 确认所有文件操作仍在 IO 线程。

### P1-20 [T5] `BookHelp` 章节内容每次全章 `readText` 读盘，无内存缓存；清理缓存被 N×M 放大
- **位置**：`help/book/BookHelp.kt:400-421, 96-123, 126-158, 358-385`；调用点 `model/ReadBook.kt:576,606`、`ReadBookViewModel.kt:422`、`service/ExportBookService.kt:314,540,735`
- **机理/证据**：`getContent` 命中缓存文件后直接 `file.readText()` 把整章读成 String，**无任何 LRU/软引用缓存**，也无按章节读写锁。阅读页每次加载章节、换源/编辑重读、导出整本（每章一次）都重新全章读盘 + 分配整章 String。更重的是 `clearInvalidCache()`：先 `appDb.bookDao.all` 全表取书，对**每一本** `clearComicCache(it)`，其中再 `getChapterList` 一次 DAO，然后对保留窗口内**每一章** `getContent` 全章读盘并跑 `AppPattern.imgPattern` 正则；`hasImageContent()`（`:365`）还会再次 `getContent` 并对每张图 `BitmapFactory.decodeFile`。复杂度 O(N·M·章节长度)。并发方面 `saveText()` 的 `writeText` 与 `getContent` 的 `readText`、`delContent` 之间**没有锁**（图片路径倒是有 `downloadImages: ConcurrentHashMap<String, Mutex>`），下载线程写、阅读线程读同一文件可能读到半截内容。
- **收益**：阅读热路径命中内存后省掉全章 `readText` 与 String 分配；`clearInvalidCache` 从 N×M 次全章读盘降到 N 次目录级操作（**待运行态验证**）。
- **风险**：正文缓存文件是「已下载内容」唯一真相源（`hasContent()` 以文件存在性判断），加内存缓存必须严格跟随 `saveText`/`delContent`/`clearCache`/`updateCacheFolder`（`:65-91`）失效；章节文件名由 `index + titleMD5` 生成（`BookChapter.kt:164-167`），换源/目录刷新后 index 变化，key 必须含 `bookUrl + bookChapter.url`，不能用 index 单独做 key；长章 String 常驻需设上限（当前章 ±3 章 + 总字节上限）；给正文加锁时不要与图片锁形成嵌套死锁。
- **改法**：① `BookHelp` 增 `LruCache<String, String>(maxBytes)`，key = `book.bookUrl + "|" + bookChapter.getFileName()`；② `saveText`/`delContent`/`clearCache`/`updateCacheFolder` 同步 remove/evictAll；文件写入改「临时文件 + `renameTo`」原子替换；③ `clearComicCache` 不再逐章 `getContent` 解析正文，改扫描图片目录文件名集合做集合运算，或缓存 `chapterFileName -> imgNames` 映射；④ 批量导出加顺序读 + 复用，避免同章读两次。
- **验证**：在 `readText` 处打点，连续翻 20 页、回看 10 页、换源重读对比次数与 Lru 命中率；StrictMode `detectDiskReads()`；Perfetto 看 `clearInvalidCache` 期间 `openat/read` 系统调用次数；回归下载→阅读→删除章节→换源→更新目录，并发写 200KB 章节同时读验证不出现半截内容。

### P1-21 [T5] `BookHelp` 图片写入被 `@Synchronized` 全局锁串行化，抵消并行下载并发度
- **位置**：`help/book/BookHelp.kt:207-217, 219-262, 273-281, 61`
- **机理/证据**：`saveImages` 用 `onEachParallel(concurrency)` 并行下载图片，但 `writeImage` 与 `isImageExist` 上的 `@Synchronized` 修饰的是 **object BookHelp 单例**，所有书、所有图片共一把全局锁。`saveImage` 至少调用 `isImageExist` 两次 + `writeImage` 一次，每张图抢 3 次全局锁，且 `writeBytes` 全程持锁 → 写盘阶段被压成串行，实际并发度≈1；图片多（漫画章几十~上百张）或 `threadCount` 设大时锁竞争明显。作者已有 per-URL 细粒度锁 `downloadImages.getOrPut(src) { Mutex() }`（`:61,228-231`），全局锁是重复且更粗的保护。该细粒度实现还有竞态：`finally` 里先 `downloadImages.remove(src)` 再 `mutex.unlock()`（`:259-260`），remove 后另一协程 `getOrPut` 会拿到**新 Mutex**，导致同一 `src` 并发重复下载（触发概率**待运行态验证**）。
- **收益**：去掉全局锁后写盘恢复到 `concurrency` 并行；修复竞态可消除重复下载。
- **风险**：去掉 `@Synchronized` 必须保证同一 `src` 并发写不产生损坏文件，需先修好 mutex 竞态；`hasImageContent` 依赖「文件存在即可用」，并发写半截文件会被判为有效；`downloadImages` 是 `ConcurrentHashMap`，改成引用计数时要防止无界增长；文件名用 `MD5Utils.md5Encode16(src)`，同名不同内容以最后写入者为准的行为需保持不变。
- **改法**：① 删除 `writeImage`/`isImageExist` 的 `@Synchronized`，同步职责收敛到 `saveImage` 的 per-`src` Mutex；② 修竞态：用 `compute(src) { _, m -> m ?: Mutex() }` 或引用计数，`finally` 顺序改为先 `unlock()` 再在确认无等待者时 remove；③ `writeImage` 改 `.tmp` + `renameTo` 原子替换；④ `isImageExist` 无锁保留，重复检查放 Mutex 内一次即可。
- **验证**：构造一章 60 张图、`threadCount=8`，统计下载完成到全部落盘耗时，观察线程 BLOCKED 在 `BookHelp.writeImage` 的占比应归零；同一 `src` 20 个协程并发 `saveImage`，统计 `getByteArrayAwait()` 调用次数应为 1；检查输出图片全部能被 `BitmapFactory.decodeFile` 解出宽高。

### P1-22 [T5] `ACache` 的 LRU 淘汰是 O(n) 全表扫描，且容量统计异步初始化造成竞态与潜在死循环
- **位置**：`utils/ACache.kt:35-36, 645-652, 657-679, 681-708, 747-783`（`:694-699` 已抽查核对）
- **机理/证据**：`MAX_COUNT = Integer.MAX_VALUE`（只限制 50MB `MAX_SIZE`），缓存文件数 n 可无限增长。`removeNext()` 每次**线性扫描整个 `lastUsageDates`**（`:756-768`）找最久未用文件，O(n)；`put()` 的 while 循环（`:695-698`）可能连续调用 k 次，单次 put 淘汰 O(k·n)，最坏 O(n²)，且扫描持有 `synchronized(lastUsageDates)` 与所有 get/put 竞争。**潜在死循环**：`removeNext()` 在 map 为空时 `return 0`（`:749-751`），若此时 `cacheSize + valueSize > sizeLimit`，`freedSize=0`、`curCacheSize` 不变，条件永远为真 → 卡死；触发条件为写入单个 >50MB 对象，或 `clear()` 后立刻写大对象，或初始化线程尚未填充 map（**触发概率待运行态验证**）。竞态：`calculateCacheSizeAndCacheCount()` 在 init 里 `Thread { }.start()` 异步计算，`cacheSize` 初始为 0，完成前所有 put 都认为缓存为空、不触发淘汰，且 `lastUsageDates` 填充与 put 并发。
- **收益**：淘汰从 O(k·n) 降到 O(k log n)/O(k)；消除死循环与初始化窗口内的暂时无界增长，50MB 上限真正生效；缓存文件多时每次 put 的 CPU 与锁持有时间预计降 1~2 个数量级（推算）。
- **风险**：`ACache` 被大量模块直接调用（`CacheManager.kt:61,107-121`、多个 Activity、`Restore.kt:211`），改内部结构必须保持 `put/getAsString/getAsBinary/remove/clear/file` 签名与磁盘文件格式（纯文件内容 + 可选时间戳头，`:506-553`）不变；`newFile(key)` 用 `key.hashCode().toString()`，不要顺手改命名规则；`mInstanceMap`（`:37`）以目录+pid 静态持有实例，换结构时注意多进程；同步初始化会在首次 get 读目录，可能把主线程 IO 变重。
- **改法**：① `calculateCacheSizeAndCacheCount()` 从裸 Thread 改为在 `ACache.get()` 里用 `CountDownLatch`/`runBlocking(IO)` 等待完成，或构造时同步算完，至少 `put()` 前 `awaitInitialization()`；② 用 access-order `LinkedHashMap<File, Long>` 或 `TreeSet<Pair<lastUsage, File>>` + `HashMap` 替代线性扫描；③ while 循环加防御 `if (freedSize == 0L && lastUsageDates.isEmpty()) break` 并设最大淘汰次数；④ `MAX_COUNT` 设合理上限（如 5000）避免 `listFiles()` 被拖慢。
- **验证**：单测预置 5000 个缓存文件，对比 `removeNext()` 耗时与持锁时间；死循环用例（`clear()` 后 `put` 60MB ByteArray）验证能返回而非挂起；冷启动立刻连续 put 100 次，验证 `cacheSize` 与目录实际字节数一致；StrictMode + Systrace 确认 `listFiles`/`delete` 不落在主线程。

### P1-23 [T6] 缓存并发槽数与线程池上限不一致，且 `threadCount` 用户可设到 999 未钳制
- **位置**：`service/CacheBookService.kt:44-46`（已抽查核对）；`model/CacheBook.kt:145-149`；`ui/config/OtherConfigFragment.kt:107-108`；`constant/AppConst.kt:25`；`service/CheckSourceService.kt:54-56`
- **机理/证据**：`AppConfig.threadCount` 默认 16，`MAX_THREAD = 9`，线程池被钳到 9，而 `onEachParallel(concurrency)` 是 `flatMapMerge(concurrency).buffer(0)`（`FlowExtensions.kt:26-34`），并发**协程槽**按 16 开 → 默认就 16 槽抢 9 线程。`OtherConfigFragment.kt:107-108` 允许设到 `1..999`，服务实例的 `threadCount` 是创建时快照、池子仍封顶 9，但 `startProcessJob` 每次读全局 `AppConfig.threadCount`，可开到 999 个并发下载协程（每个含 Room 查询、网络请求、章节正文 String、`Coroutine` 对象），全部压向 OkHttp dispatcher 与 9 线程池。`CheckSourceService`、`MainViewModel`、`SearchModel` 是同一模式。是否触发 OOM/ANR **待运行态验证**。
- **收益**：默认场景消除 7 个空转排队槽；极端配置把 999 个并发协程/请求压回 ≤9，避免连接风暴与内存放大（约两个数量级的并发对象数，推算）。
- **风险**：`threadCount` 是用户可见设置，直接钳制会让填了 64/999 的用户感觉失效；`CacheBookService` 的池是 `private val` 快照，改设置后服务不会重建池子，需明确「重启服务生效」；并发槽同时决定多本书并行下载数，改小影响多书吞吐。
- **改法**：① `AppConfig` 增只读派生 `val effectiveThreadCount get() = threadCount.coerceIn(1, AppConst.MAX_THREAD)`；② 所有 `onEachParallel(AppConfig.threadCount)`（`CacheBook.kt:147`、`CheckSourceService.kt:116`、`MainViewModel.kt:145` 等）统一替换；③ `CacheBookService.kt:44` 读同一派生值，让池大小与并发槽严格相等；④ 配置变更时（`MainActivity.kt:358` 已有 `observeEvent(PreferKey.threadCount)`）对运行中的服务发 stop 重建，或把 `cachePool` 改成可重建并 close 旧池；⑤ `NumberPickerDialog.setMaxValue(999)` 收紧到 `MAX_THREAD` 并在 summary 说明。
- **验证**：埋点统计同时活跃的 `flatMapMerge` 内部 flow 数与 `cachePool` 活跃线程数（改前 16/9、设 999 为 999/9，改后恒等 ≤9）；低内存设备设 999 缓存 1000 章，观察 PSS 峰值与 `runningCallsCount()`；回归多书并行缓存与校验书源。

### P1-24 [T6] 每章一次 Room 单点查询，且在 `@Synchronized` 锁内做磁盘 IO
- **位置**：`model/CacheBook.kt:305, 314-321`；对照 `service/ExportBookService.kt:294-297`
- **机理/证据**：`download()` 带 `@Synchronized`（`:305`），取到 `chapterIndex` 后在**锁内**调用 `appDb.bookChapterDao.getChapter(book.bookUrl, chapterIndex)`（`:318`）——Room 同步查询走 SQLite IO。整本缓存 N 章 = N 次独立 SQL + N 次 Cursor + N 次 `BookChapter` 反序列化。更糟的是 `startProcessJob` 会对同一本书反复 `emit(model)`（`:133-139` while 循环），`onEachParallel` 的多个槽并发进入同一个 `download()`，因 `@Synchronized` 全部在锁上串行等待这次 DB IO，把 9~16 并发度退化成「1 个查库 + 其余阻塞」。`:328` 的 `BookHelp.hasImageContent` 还会再读一次章节文件并 `BitmapFactory.decodeFile`，同样在锁内。对比导出路径 `getAllContents()`（`ExportBookService.kt:294-297`）是一次 `getChapterList` 取全表再 `forEach emit`。
- **收益**：N 次单点查询降为 1 次范围查询，消除锁内 IO 串行化；3000 章时 SQL/Cursor 从 3000 → 1（**待运行态验证**）。
- **风险**：`getChapter` 查的是「当前最新」章节，目录可能在下载中被刷新（`CacheBookService.kt:122-134`），预取快照会拿到旧 `BookChapter`，影响换源后下载正确性与 `chapter.isVolume` 判断；断点续传依赖 `BookHelp.hasContent` 按当前文件判断，预取不能改变语义；`getChapterList` 一次拉大书全表会瞬时占内存，需权衡。
- **改法**：① `CacheBookModel` 增 `private var chapterCache: SparseArray<BookChapter>?`，首次 `download()` 用 `getChapterList(book.bookUrl, start, end)`（`addDownload` 已知 start/end，`:239-249`）一次性预取并建索引，缺失时回退单点查询；② DB 查询与 `hasImageContent` 移出 `@Synchronized`，锁内只做「取 index、加入 `onDownloadSet`、释放锁」；③ 目录刷新时 `chapterCache = null` 失效；④ 用 `SparseArray` 避免 HashMap 装箱。
- **验证**：在 `getChapter`/`getChapterList` 加计数埋点，缓存同一本 3000 章书籍对比 SQL 次数与总耗时；Systrace 看 `download()` 锁等待（monitor contention）时长是否归零；回归下载中途刷新目录、换源、断点续传（删若干章缓存文件重下）。

### P1-25 [T6] `CompositeCoroutine` 只增不减，整本缓存累积 N 个已完成任务对象，取消时放大成 N 次 `DEFAULT.launch`
- **位置**：`model/CacheBook.kt:197, 348-352`；`help/coroutine/CompositeCoroutine.kt:73-82`；`help/coroutine/Coroutine.kt:145-152`
- **机理/证据**：`tasks = CompositeCoroutine()`，每章 `tasks.add(it)`，但 `onFinally()`（`:294-300`）只 `postEvent` 与移除 `cacheBookMap`，**从不调用 `tasks.remove/delete`**；`CompositeCoroutine.delete()`（`:63-71`）无人调用。整本 N 章缓存期间 `tasks` 常驻 N 个 `Coroutine` 对象（每个持有 Job、6 个回调闭包与 HashSet 节点）。更严重的是 `stop()` 调 `tasks.clear()` → 对 N 个**已完成** job 逐一 `cancel()`，而 `Coroutine.cancel()` 里 `DEFAULT.launch(executeContext)`（`DEFAULT` 是进程级 `MainScope()`，**不判断 job 是否已完成**）→ 点一次「停止下载」瞬间投递 N 个短任务。N=3000 时是一次明显的任务风暴。另 `onCancel(index)`（`:289-292`）里 `if (!isStopped) waitDownloadSet.add(index)`，而 `stop()` 中 `isStopped = true` 在 `tasks.clear()` **之后**（`:230-236`），时序上依靠 `DEFAULT.launch` 异步调度才没有重复入队，属脆弱的隐性依赖。
- **收益**：释放 O(N) 常驻对象；停止下载从 N 次 `launch` 降为 O(在跑任务数)（≤并发槽数），消除取消调度尖峰（**待运行态验证**）。
- **风险**：`onCancel` 承载「取消后把章节放回等待队列」语义，改成完成后立刻移除必须保证 `tasks.clear()` 仍能取消**仍在跑**的任务并触发其 `onCancel`，否则章节既不在 `waitDownloadSet` 也不在 `onDownloadSet` 会丢失；`stop()` 的 `isStopped` 与 `clear()` 顺序调整可能让已成功章节被重新入队；`CompositeCoroutine` 是全项目共用类，改 `clear()` 语义会影响搜索/朗读等调用方。
- **改法**：① `CacheBook` 的 `onFinally` 链改为 `onFinally { onFinally(); tasks.delete(thisCoroutine) }`（`Coroutine` 暴露自身引用或加 `invokeOnCompletion` 自清理钩子）；② `Coroutine.cancel()` 加守卫 `if (job.isCompleted) return`；③ `stop()` 改为先 `isStopped = true`、再 `waitDownloadSet.clear()`、最后 `tasks.clear()`；④ `Coroutine.cancel()` 里用 `scope.launch(executeContext)` 替代 `DEFAULT.launch`，让取消回调纳入结构化作用域。
- **验证**：在 `CompositeCoroutine.add/delete/clear` 与 `Coroutine.cancel` 埋点，缓存 3000 章过程中 `tasks.size` 应始终 ≤ 并发槽数（改前单调增到 3000）；取消时打印 `DEFAULT.launch` 次数；Memory Profiler 看缓存一整本后 `Coroutine`/`BookChapter` 留存数；回归取消后立即重新开始下载，章节不重复不丢失。

### P1-26 [T6] 批量缓存每章 2 次 UI 事件 + 服务每秒 1 次无效事件/通知重建，主线程消息被刷屏
- **位置**：`service/CacheBookService.kt:68-75`；`model/CacheBook.kt:294-300`；`help/book/BookHelp.kt:166-173`；`ui/book/cache/CacheActivity.kt:284-291`
- **机理/证据**：每完成一章触发两次主线程事件：`BookHelp.saveContent` 的 `postEvent(SAVE_CONTENT, Pair(book, chapter))` 与 `onFinally` 的 `postEvent(UP_DOWNLOAD, bookUrl)`；订阅方 `CacheActivity` 对两者都调 `notifyItemChanged(bookUrl)`，而该函数（`:284-291`）要 `adapter.getItems().forEachIndexed` **线性扫描全部书籍**再触发一次局部重绑（含格式化、`ProgressBar` 更新、`isStop()` 加锁）。即每章 ≈ 2 次主线程消息 + 2 次 O(书架书数) 扫描 + 2 次重绑；3000 章 ≈ 6000 次。叠加 `onCreate` 里 `lifecycleScope`（`LifecycleService` 默认 Main）每秒无条件执行 `CacheBook.downloadSummary`（遍历 `cacheBookMap`）、`upCacheBookNotification()`（每次 `NotificationCompat.Builder.build()` + `notificationManager.notify()` 跨进程 Binder）以及 `postEvent(UP_DOWNLOAD, "")`——传空串，订阅方按 `bookUrl` 匹配必然找不到，**纯属无效刷新**，且整个缓存期间（大书可数十分钟）持续，暂停时也刷。
- **收益**：主线程消息从 ~2N/章 + 1/s 降到固定频率；3000 章场景约减少两个数量级（推算），列表滑动掉帧与通知栏功耗改善。
- **风险**：`UP_DOWNLOAD` 是 `CacheActivity` 进度数字与播放/停止图标的唯一刷新来源，节流会让显示滞后；前台服务通知必须持续可见（可只在文本变化时 notify，不能取消）；删除 `postEvent(UP_DOWNLOAD, "")` 前需全局 grep 确认无其它订阅方（本次 grep 显示仅 `CacheActivity.kt:302`）。
- **改法**：① `onFinally`/`saveContent` 逐章事件改节流（`MutableStateFlow` 或 `AtomicLong lastPostTime`，仅当间隔 >500ms 或完成数跨 10 的整数倍才 post），`cacheChapters` 集合仍逐章 `add` 保证数据不丢；② `onCreate` 循环改为「`newText != notificationContent` 才赋值并 notify」；③ 删除 `:73` 的空串事件，改为只发一次带 `bookUrl` 的收尾事件；④ `notifyItemChanged(bookUrl)` 的线性扫描改 `HashMap<bookUrl, position>` 索引，O(1) 定位。
- **验证**：埋点统计 3000 章缓存中 `postEvent(UP_DOWNLOAD)`、`SAVE_CONTENT`、`notificationManager.notify` 次数；Perfetto 看主线程 `Choreographer#doFrame` 与 Looper 消息密度；回归进度最终值、停止按钮状态、暂停/无任务时通知仍存在。

### P1-27 [T6] 导出/下载服务的进度回写与通知重建无节流，按章 + 按秒双重触发
- **位置**：`service/DownloadService.kt:152-159, 240-269`；`service/ExportBookService.kt:300-304, 573-575, 680-688`
- **机理/证据**：`DownloadService` 的 `upStateJob` 未指定 dispatcher（`lifecycleScope` 默认主线程），每秒 `queryState()` 跨进程 `downloadManager.query()` Cursor 遍历，并对**每个**下载条目调 `upDownloadNotification()`——每次新建 `NotificationCompat.Builder`、新建两个 `servicePendingIntent`（系统级 token）、`build()`、`notify()`；即使状态是 PENDING/PAUSED/已成功、进度未变也全量重建。导出侧 `getAllContents`（`:301`）、`setEpubContent`（`:574`）、`CustomExporter.setEpubContent`（`:680`）与 `onProgressing`（`:686-688`，每个 resource 一次）都是**每章/每资源一次** `postEvent(EXPORT_BOOK, ...)`，订阅方同样全列表扫描 + 重绑。3000 章 EPUB 导出 ≈ 3000+ 次主线程事件。
- **收益**：主线程消息与 PendingIntent/通知 Binder 调用从 O(章节数) 降到固定 N 次（如每 1%/1s），通知栏功耗下降（**待运行态验证**）。
- **风险**：`exportProgress` 是进度条唯一数据源，`CustomExporter` 的 `progressBar` 用浮点累加跨「写内存 + 写硬盘」两阶段（`:681/686`），节流/合并会改变进度曲线，直接丢事件会导致进度跳变或不到 100%；`successDownload(id)` 只在 `queryState()` 里触发（`:190`），降低轮询频率会推迟「下载完成自动打开文件」；前台服务通知必须保持 ongoing 与取消按钮可用。
- **改法**：① `checkDownloadState()` 改 `lifecycleScope.launch(IO)`，缓存上一次 `status/progress/max`，仅变化或跨 5% 才 notify，PendingIntent 首次创建后复用；② 状态查询改 `ACTION_DOWNLOAD_COMPLETE` 广播 + 低频轮询，或 `ContentObserver`；③ 导出侧抽 `throttlePost(bookUrl)`：用 `AtomicInteger lastEmitted`，仅当 `index - lastEmitted >= max(1, total/100)` 或 `index == total-1` 才 post，`exportProgress` 仍每次更新；④ `onProgressing` 同样按百分比节流；⑤ 结束/失败时强制发一次最终事件。
- **验证**：埋点统计 `notify`、`servicePendingIntent` 创建、`postEvent(EXPORT_BOOK)` 次数，3000 章导出应从数千降到 ~100；宏基准测导出总耗时；回归进度条最终 100%、成功/失败文案、下载完成自动打开、通知取消按钮。

### P1-28 [T6] 分割 EPUB 导出：每生成一个 epub 都全表查一次目录、同步加载一次封面
- **位置**：`service/ExportBookService.kt:716-723, 793-800`；关联 `:505-519, 670-690`
- **机理/证据**：`CustomExporter.export()`（`:655-694`）按 `paresNumOfEpub(scope.size, size)` 生成 K 个 epub 并逐个调 `setEpubContent`；每次重新 `getChapterList(book.bookUrl)` 拉**全书**章节表并 `forEachIndexed` 全量遍历过滤 `scope`（`:716-723`，注意 `:721` 的 `return@forEachIndexed` 只是 continue，循环仍遍历全表），然后 `subList` 取自己那段 → K 次全表 DB 查询 + K×O(N) 过滤，复杂度 O(K×N)，`size` 可小到 1 时 K=N → O(N²)。同时 `createEpubs()` 对每个 epub 都调 `setCover()`，而它用 `Glide.with(this).asFile()...submit().get()`（`:505-511`）**同步阻塞**等封面；`setAssets`（`:800`）也重复读模板。N=3000、size=100 → K=30，即 30 次全表查询（约 9 万次反序列化）与 30 次 Glide `.get()`（**待运行态验证**）。
- **收益**：目录查询与过滤从 K 次降到 1 次（O(K×N)→O(N)），封面加载从 K 次降到 1 次，分割导出大书耗时显著下降。
- **风险**：`scope` 是 `Set<Int>` 且 `subList` 依赖「按 index 升序」分段假设，一次性预切必须保持相同顺序；导出中目录被更新（`refreshChapterList`，`:215-229`）会改变索引，预切快照可能与最终目录不一致；`LazyResource`/`coverImage` 若被多个 epub 共享可能出现资源所有权问题，需逐个 new 但复用同一 `File`；`:791` 的 `fileDoc.find(filename)?.delete()` 仍需每文件执行。
- **改法**：① `CustomExporter.export()` 开头一次性 `val allChapters = getChapterList(book.bookUrl)`，按 `scope` 过滤成 `selected` 再 `chunked(size)`，`paresNumOfEpub` 直接取 `chunks.size`，`setEpubContent` 改接收 `chapterList: List<BookChapter>`，删掉 `:716-723`；② `createEpubs` 前解析一次封面 `loadCoverOnce()`，`setCover` 改接收该文件并只 new `LazyResourceProvider`；③ `contentModel = setAssets(...)` 提到循环外（留意仍要每文件 delete）；④ 保留 `:733` 的 `ensureActive()` 在分段循环内。
- **验证**：埋点统计 `getChapterList` 与 `submit().get()` 次数（改前 = K、改后 = 1）；用 3000 章 / size=100 做 A/B，复用 `ExportBookService.kt:692-693` 已有 `elapsed` 日志与 PSS 峰值；回归分割文件数量、每册章节范围、`epubScope`/`epubSize` 解析、`exportToWebDav`、封面显示。

### P1-29 [T6] 导出取消传播不完整：停止后不可中断的 `EpubWriter.write` 仍会跑完并持有服务实例
- **位置**：`service/ExportBookService.kt:117-120, 203-210`；关联 `:370-373, 521-586, 125-132`
- **机理/证据**：用户点「取消」只 `notificationManager.cancel` + `stopSelf()`（`:117-120`），`onDestroy()`（`:125-132`）只清 `exportProgress/exportMsg/waitExportBooks` 并发事件，**没有 `exportJob?.cancel()`**。`exportJob`（`:170` `lifecycleScope.launch(IO)`）依靠 `LifecycleService` 在 `onDestroy` 取消，但取消是协作式：`EpubWriter().write(epubBook, bookOs)` 是同步阻塞 IO，内部无 suspend 点、无 `ensureActive()`，必须把整个 epub 写完才返回；`setEpubContent`/`getAllContents` 的 `collectIndexed` 里也没有 `ensureActive()`（只有 `CustomExporter.setEpubContent:733` 有），仅 `catch` 里的 `ensureActive()`（`:204`）能重新抛出。取消后仍可能继续写几十 MB、继续 `postEvent`、协程闭包持有已 `stopSelf` 的 Service → 生命周期泄漏；通知已 cancel，用户看到「已取消」但后台仍在跑。持续时间取决于文件大小（**待运行态验证**）。
- **收益**：取消后停止时间从「写完整个文件」降到「当前章节写完」，更早释放 Service 与 `epubBook`（可能几十 MB，见 P0-04）。
- **风险**：中途取消留下不完整 `.epub`，虽然 `:356` 下次导出会删，但 App 被杀在写盘中会残留坏文件可能被用户看到/上传 WebDAV；`exportProgress`/`exportMsg` 在 `onDestroy` 被 clear，显式取消后再写 `exportMsg` 会与 UI 状态冲突；`catch (e: Throwable)` 会捕获 `CancellationException`，改动必须保留重新抛出，否则取消被当成「导出出错」。
- **改法**：① `IntentAction.stop` 分支先 `exportJob?.cancel()` 再 `stopSelf()`，`onDestroy` 也补一次；② `getAllContents`/`setEpubContent` 的 `collectIndexed` 首行加 `currentCoroutineContext().ensureActive()`，`mapAsyncIndexed` transform 内也加；③ 写盘改「临时文件 + 原子提交」：写 `$filename.tmp`，完成后 `ensureActive()` 再 rename，取消时 `runCatching { tmp.delete() }`；④ `onProgressing`（`:821-823`）加 `if (!isActive) throw CancellationException()`；⑤ `catch` 中 `if (e is CancellationException) throw e` 优先，`finally` 判断取消则不再 postEvent 覆盖状态。
- **验证**：埋点记录「收到 stop」到「`exportJob` 结束」时间差，100MB+ EPUB 改后应 <1 章耗时；取消后检查无 `.tmp` 残留、通知栏无残留、`exportMsg` 不显示 ERROR；LeakCanary 确认 Service 可回收；回归正常导出、`exportToWebDav`、分割导出中途取消。

### P1-30 [T7] 滤镜/阈值滑块实时触发全量 `notifyItemRangeChanged`，叠加 `skipMemoryCache` 造成重复解码
- **位置**：`ui/book/manga/recyclerview/MangaAdapter.kt:248, 263`；`config/MangaColorFilterDialog.kt:47`；`config/MangaEpaperDialog.kt:34`；`model/BookCover.kt:152`
- **机理/证据**：`setMangaImageColorFilter`/`enableMangaEInk`/`updateThreshold`/`enableGray`（`:248-279`）全部 `notifyItemRangeChanged(0, itemCount)`（整章页数可数百），每次触发完整 requestLayout 与所有 attached VH 重新 `onBind` → `loadImageWithRetry` → 重新 Glide `into`。而 `loadManga` 设了 `skipMemoryCache(true)`，解码后的大 Bitmap 不进 Glide 内存缓存，只留 `DiskCacheStrategy.ALL` 的 RESOURCE 磁盘缓存 → 每次重绑都从磁盘重新 decode 完整大 Bitmap。5 个滑块各自 `onChanged` 直接回调，拖动一次几十次回调 → 几十次 `O(章节页数)` 通知 + 几十次大图解码；阈值滑块还叠加 P0-07 的 O(W×H) 循环。其中 `setMangaImageColorFilter` 尤其浪费：颜色矩阵最终只是 `binding.image.colorFilter = ColorMatrixColorFilter(...)`（`:127`），是 View 绘制属性，完全不需要重新加载图片。（Glide activeResources 弱引用可能让「请求完全不变」的 colorFilter 分支免于重解码，**待运行态验证**；transformation 实例变化导致缓存 key 改变、必然重解码是确定的。）
- **收益**：colorFilter 改只遍历可见 ViewHolder 直接设置，其余三个改 payload 局部刷新 + 防抖，可把每次滑块回调从「O(章节页数) + N 次大图解码」降为「O(可见 1~2 页) + 0 次解码」。
- **风险**：`ColorMatrixColorFilter` 与 `Epaper/GrayscaleTransformation` 是两套独立机制，跳过 `onBind` 直接设 colorFilter 时必须保证 `PageViewHolder.onBind()` 中的 `setImageColorFilter()`（`:106-107`）仍执行，否则 VH 复用后新页丢失滤镜；横竖屏切换依赖全量 `notifyDataSetChanged()` 重设 `isHorizontal` 与 `FIT_XY/FIT_CENTER`（`ReadMangaActivity.kt:549-551`），**不能一并改**；payload 方案不得改变 override/transformation。
- **改法**：① `setMangaImageColorFilter` 改为遍历可见 holder 直接 `setImageColorFilter()`；② 三个 transformation 类方法改带 payload 的局部刷新，`onBindViewHolder(holder, position, payloads)` 中只替换 transformation 后重新 `into`；③ 两个 Dialog 的 `onChanged` 加 150ms debounce；④ 保留横竖屏切换的全量刷新不动。
- **验证**：Allocation Tracker 过滤 `Bitmap`/`BitmapFactory.decode` 统计拖动 3 秒分配次数；Perfetto 看主线程 `onBindViewHolder`/`notifyItemRangeChanged` 耗时占比；FrameTimeline jank 帧数对比；回归横竖屏切换与滤镜在复用后生效。

### P1-31 [T7] 捏合缩放每个 MOVE 事件都改 `layoutParams.height` 并 `requestLayout()`
- **位置**：`ui/book/manga/recyclerview/WebtoonRecyclerView.kt:193, 202-207, 209-218`
- **机理/证据**：`onScale()` 由 `WebtoonFrame.ScaleListener.onScale`（`:102-105`）在每个 `ScaleGestureDetector` 回调触发（60~120 Hz）。每次写 `layoutParams.height` 并 `requestLayout()`，导致 `WebtoonFrame → WebtoonRecyclerView` 整棵子树 measure/layout；`MangaLayoutManager` 的 3/4 屏 `extraLayoutSpace` 会额外布局多个持有大图的 item，每个 `AppCompatImageView` 重新测量。而 `setScaleRate()`（`:188-191`）只写 `scaleX/scaleY`，本属纯绘制属性、无需 layout。
- **收益**：去掉 `requestLayout()` 后捏合回调降为 O(1) 属性写入 + invalidate，捏合期间 measure/layout 从每秒 60~120 次降为 0（**待运行态验证**）。
- **风险**：`layoutParams.height = originalHeight / currentScale` 是为了 `currentScale < 1`（`MIN_RATE = 0.5f`，`:371`）时内容仍填满屏幕，直接删除会导致缩小态大面积空白，需用 `translationY`/`pivotY` 或父容器 clip 补偿；`originalHeight`/`halfHeight` 参与 `getPositionY()` 边界 clamp（`:104-110`），改动影响横屏与边缘回弹判定；与 P0-05 降采样联动需重新校准高度。
- **改法**：① 高度补偿改纯绘制变换（`setTranslationY`/`setScaleY` 组合），删除 `layoutParams.height` 写入与 `requestLayout()`；② 若必须保留，至少加阈值 `if (abs(newHeight - layoutParams.height) > 8) { …; requestLayout() }`，降为每 8px 一次；③ `x/y` 继续用 `translationX/translationY` 属性 setter（已是 O(1)）。
- **验证**：Systrace 抓捏合 3 秒期间 `RecyclerView.onMeasure/onLayout` 调用次数与总耗时；`dumpsys gfxinfo` 帧率与掉帧数；回归 0.5×/3× 边界与横屏。

### P1-32 [T8] `ProgressManager` 静态监听器表在图片加载失败/取消时不移除，泄漏 ViewHolder 与 Activity
- **位置**：`help/glide/progress/ProgressManager.kt:10-14, 26-30, 34-39`（`:26-39` 已抽查核对）；`ProgressResponseBody.kt:46-50`；`ui/book/manga/recyclerview/MangaVH.kt:66-70, 79-85`
- **机理/证据**：`listenersMap` 是 `object` 单例的静态 `ConcurrentHashMap`，进程级生命周期。`addListener` 直接 `listenersMap[url] = listener`；**唯一移除点**是 `onProgress` 收到 `isComplete == true` 时 `removeListener(url)`，而 `ProgressResponseBody.kt:48` 明确 `isComplete = (bytesRead == -1L)`，即只有响应流正常读到 EOF 才为 true。网络中断/超时、`IOException`、Glide 取消请求、HTTP 404、以及 RecyclerView 复用 VH 换到另一个 `imageUrl` 时都不会回调完成；`MangaVH.kt:79-93` 的 `onLoadFailed` 与 `onResourceReady` 两个回调里都**没有** `removeListener`（`:66` 的移除只针对本次绑定的 imageUrl，旧 imageUrl 残留无人清理）。泄漏的 lambda 捕获 `mProgress`（TextView）→ `MangaVH`/`itemView` → Activity Context。**无上界、无 TTL、无容量上限**。这是确定性泄漏，与已修复的 `IntentData`（容量 8 + TTL + 消费即删）不同位置、不同数据。
- **收益**：消除 Activity/View 泄漏链；漫画页长时间滚动后 heap 常驻对象与 GC 次数下降（100 张失败图约 100 个 VH 引用链驻留，**待运行态验证**）。
- **风险**：`onLoadFailed` 直接 remove 需留意同一 URL 被多个 VH 同时加载的竞争（后完成者被先失败者提前移除，仅影响进度显示）；`onProgress` 的 `isComplete` 移除逻辑必须保留；value 改 `WeakReference` 时 Java 侧 lambda 无其它强引用会被立即回收，导致进度回调丢失。
- **改法**：① `MangaVH` 的 `onLoadFailed`、`onResourceReady` 两个分支开头都补 `ProgressManager.removeListener(imageUrl)`；② VH 的 `onViewRecycled` 兜底移除，`ReadMangaActivity.onDestroy` 按当前可见页 URL 清理；③ 兜底：`listenersMap` 加容量上限 + TTL 淘汰（参考 `IntentData.evictIfNeeded()`）；④ 可选 value 改 `WeakReference<OnProgressListener>` + VH 强持有 listener 字段。
- **验证**：接 LeakCanary，打开漫画页 → 断网/注入无效 URL → 快速滑动 100+ 页 → 返回，观察 `listenersMap → MangaVH → Activity` 引用链；Heap Dump 统计 `listenersMap.size` 修复前随失败次数单调增长、修复后回落稳定；回归正常加载时进度百分比仍显示。

### P1-33 [T8] `ContentProcessor.patternCache` 以「章节标题」拼接正则为 key，静态无淘汰
- **位置**：`help/book/ContentProcessor.kt:30-34, 38-46, 54-56, 113-115, 127`（`:30-56` 已抽查核对）
- **机理/证据**：缓存 key 是 `"^(\s|\p{P}|${书名})*${章节标题}(\s)*"`，由 `book.name` 与 `chapter.title` **动态拼接，每章不同**。`getContent()` 处理每章「去除重复标题」时调一次 `getOrPut`（`:115`），替换规则分支命中时再加一次（`:127`）；缓存内容为编译后的 `Pattern` + 原 regex 长字符串。`patternCache` 在 `companion object`（进程级），全项目 Grep 确认**只有 `getOrPut`/`put`，没有任何 `remove`/`clear`/TTL/容量上限**。一本 1000 章的书翻完 ≈ 1000 条，书架多本累计可达上万条 `Pattern` + 长 String key，常驻堆永不释放；`upReplaceRules()`（`:48-52`）还遍历同样只增不减的 `processors`。另 `processors` 的 key `bookName + bookOrigin` 也永不移除（value 是 `WeakReference`，属同文件次要问题）。**与已修复项的区别**：`IntentData` 修的是搜索结果大对象且已有淘汰；本处是正文处理链路上章节标题派生的正则缓存，位置与数据均不同。
- **收益**：常驻条目从 O(累计章节数) 降为 O(固定上限)，释放上万 `Pattern`/String（`upReplaceRules` 遍历成本同步下降，**待运行态验证**）。
- **风险**：淘汰后同一章重复处理会重新 `Pattern.compile`（CPU 回退，但这类 regex 跨章复用概率≈0，命中率极低）；`ConcurrentHashMap` 换成 access-order `LinkedHashMap` LRU 需自行同步（`getContent` 可能被并发调用）；`processors` 一并改有界时需保证 `ContentProcessor` 被回收后重建时 `upReplaceRules()` 仍重新加载规则。
- **改法**：**推荐方案 2**（最简单且内存从 O(n) 变 O(1)）：这类「一次性正则」本就不该缓存——`getCachedPattern` 直接 `Pattern.compile(regex)`，删掉 `patternCache`。备选方案 1：改 `androidx.collection.LruCache<String, Pattern>(256)` 或 access-order `LinkedHashMap` + `removeEldestEntry`（需 `@Synchronized`）。另 `processors` 改 `LruCache<String, WeakReference<ContentProcessor>>(64)`，补 `clearCaches()` 在书源/替换规则更新时调用。
- **验证**：Heap Dump 统计 `patternCache` entry 数与 retained size（修复前随缓存章节数线性增长，方案 1 稳定 ≤256、方案 2 恒为 0）；连续缓存 5 本长书对比 PSS；单测保证「去除重复标题」结果改前/改后完全一致（含中英文/标点/空格标题）。

---

## 五、P2 发现（22 条，概要级）

> P2 为局部或低频改善。完整七要素见各子代理原始报告；此处给出定位与改法，便于排期时快速取舍。

| 编号 | 域 | 问题 | 位置 | 建议改法 | 主要风险 |
|---|---|---|---|---|---|
| P2-01 | T1 | 空/消息页 `TextPage.format()` 在滚动模式按帧重复构建，UI 线程逐字符 native 测量 | `TextPageFactory.kt:85-101, 141-161`；`TextPage.kt:144-187`；`ContentTextView.kt:109-123, 661-667` | 按 `(msg 文本, viewWidth, paint 版本)` 缓存格式化结果；占位页按 `(title, chapter, layoutVersion)` 同样缓存，`upStyle()/upLayout()` 清空 | 改字号/字体/边距/旋转后缓存必须失效；`textLines` 可变，缓存对象被长期持有后可能被改串页 |
| P2-02 | T2 | 结果集双通道冗余传递（`postEvent` + `IntentData`）+ `pages`/`currentPage` 死字段 + 一次 `addAll` 浅拷贝 | `SearchContentActivity.kt:342-347, 246-248, 264-266, 304-306`；`SearchContentViewModel.kt:42-44`；`IntentData.kt:34-47` | 保留 `IntentData` 单通道，删 `postEvent` 与 `ReadBookActivity.kt:1697-1699` observer；删 `pages/currentPage`；`SearchMenu.upSearchResultList` 直接保存引用；消费后显式清 key | **绝不能**把列表塞进 result Intent/Bundle（会 `TransactionTooLargeException`）；删 observer 前确认无其它路径依赖；`IntentData` TTL 是惰性淘汰，机制仍在、非失效 |
| P2-03 | T3 | `BOOKSHELF_REFRESH` 直接全量 `notifyDataSetChanged`；「最后更新时间」每 30 秒全表 notify | `BooksFragment.kt:287-291, 231-237`；`BaseBooksAdapter.kt:96-98`；`BookshelfFragment2.kt:280-282`；`BaseBookshelfFragment.kt:215-230` | 改可见区间 `notifyItemRangeChanged(first, count, payload)`；`upLastUpdateTime()` 只刷可见范围；定时器改 `forEachVisible` | **关键**：`style1/BooksAdapterGrid.kt:32-41` 的 payload `when` 不处理 `lastUpdateTime`/`group`/`tags`，改用 payload 前必须补齐，否则网格视图不更新 |
| P2-04 | T3 | 书架 item 布局多余 ViewGroup 嵌套 + 全尺寸前景 View 叠加，未设 `setHasFixedSize` | `res/layout/item_bookshelf_grid.xml:15-23, 25-28, 85-94`；`item_bookshelf_list.xml:227-236`；`BooksFragment.kt:110-115` | 内层 `ConstraintLayout` 换 `FrameLayout`/`<merge>`；删 `vw_foreground` 改用根 `android:foreground`；两处 `initRecyclerView` 加 `setHasFixedSize(true)` | `vw_foreground` 承载 TV 焦点/点击涟漪；`CoverImageView` 依赖父容器给的 width 算 7:5 高度；`showLastUpdateTime` 开关可能改变 item 高度，需确认恒定 |
| P2-05 | T3 | `DragSelectTouchHelper` 触摸热路径无条件拼接日志字符串（`Logger.DEBUG` 声明后从未使用） | `DragSelectTouchHelper.kt:210-213, 276-279, 268, 971-975`；`DebugLog.kt:24-31`；`LogUtils.kt:40` | 复用 `LogUtils.kt:40` 的 `inline fun d(tag, lazyMsg: () -> String)`，调用处改 lambda；或 `Logger.d` 内 `if (!DEBUG) return` + 调用点 `if (isDebug)` 包住 | 极低；Debug 包仍需能输出日志，`logSelectStateChange`/`stateName` 一并惰性化 |
| P2-06 | T4 | 缓存策略边界失效：弱引用 Scope 被 GC 回收即重建、缓存满后 `getOrPutLimit` 只算不存、`AnalyzeByRegex`/TXT 目录规则每次重编译 | `model/SharedJsScope.kt:28-36, 65-74`；`AnalyzeRule.kt:76-77, 789-800`；`utils/MapExtensions.kt:21-31`；`AnalyzeByRegex.kt:9-14, 32-35`；`localBook/TextFile.kt:443-452` | `scopeMap` 改强引用 `LruCache<String, Scriptable>(8~16)` 并保留 `remove()` 失效入口；`getOrPutLimit` 换真正 LRU；`AnalyzeByRegex` 加 `LruCache<String, Pattern>`；`TextFile` 按启用规则版本号缓存 `List<Pair<TxtTocRule, Pattern>>` | 强引用后书源编辑 jsLib 需显式失效；`scope.sealObject()` 必须保留；LRU 换结构注意线程安全；TXT 规则缓存需监听 `txtTocRuleDao` 变更 |
| P2-07 | T4 | 每个请求重复拆分/合并 Cookie 并全局强制 `no-cache`，静态资源无法复用 | `AnalyzeUrl.kt:608-630`；`CookieManager.kt:55-62, 101-107`；`CookieStore.kt:54-70`；`HttpHelper.kt:78-81` | `CookieStore` 增「按 domain + 版本号」缓存已拼好的 cookie 串，`setCookie/replaceCookie/removeCookie` 时失效；HTTP 缓存**不要全局开启**，只对白名单静态资源用单独带 `Cache` 的 client | **书源兼容性风险高**：动态页/反爬依赖实时响应；Cookie 4096 字节裁剪与 session 优先级语义必须不变；`setCookie()` 写回 `headerMap` 的副作用被 `getGlideUrl` 等依赖 |
| P2-08 | T4 | `ObsoleteUrlFactory` 每个连接两次构建 Client 并创建独立 Dispatcher，旁路全局并发上限 | `help/http/ObsoleteUrlFactory.kt:94-102, 375-406`；`App.kt:99` | `open()` 的 `newBuilder().proxy(proxy).build()` 延迟到 `buildCall()` 一次完成；`Dispatcher` 改进程级单例并显式设 `maxRequests`/`maxRequestsPerHost`（如 16/4） | `:399` 注释说明独立 Dispatcher 是为兼容 `HttpURLConnection` 语义的有意设计，复用可能影响 WebView/ExoPlayer；`interceptors().clear()` 会移除全局 gzip/UA/Cookie 拦截器，需补齐 |
| P2-09 | T5 | `ACache` 读路径重复读盘（`getAsBitmap` 调 `getAsBinary` 两次）、每次读写文件 mtime、`put` 主线程同步 IO | `ACache.kt:264-287, 379-383, 415-422, 710-717, 96-106`；`WebViewActivity.kt:60-64`；`ReadBookActivity.kt:209-213` | `val data = getAsBinary(key) ?: return null` 复用；`clearDateInfo` 返回视图/offset 而非 `copyOfRange`；`setLastModified` 加节流；提供 `suspend` 版走 IO；至少把淘汰扫描移出主线程 | `setLastModified` 是 LRU 持久化依据，完全删除会让冷启动后 LRU 顺序退化；`isDue`/`clearDateInfo` 的文件头时间戳格式不能跳过过期判断；`put` 改异步会改变「写入已完成」时序 |
| P2-10 | T5 | `allowMainThreadQueries()` 全开，书架等 UI 入口存在主线程同步 Room 查询 | `data/AppDatabase.kt:66-73`；`BooksFragment.kt:164-167`；`BookshelfFragment2.kt:145-147`；`help/CacheManager.kt:82-88`；`help/storage/BackupConfig.kt:17-21` | 短期把两处 Flow 实参改 `withContext(IO)` 预取，`CacheManager.get` 提供 suspend 版；中期 Debug 构建移除该开关，用 StrictMode 收集违例逐个迁移 | **改动面极大**：同步 DAO 遍布 UI/Model/JS 引擎，直接关会导致大量现存调用崩溃，必须分版本迁移；`fallbackToDestructiveMigration()` 在 schema 不匹配时清库，新增索引必须补 `AutoMigration(81→82)` |
| P2-11 | T6 | 全局 `successDownloadSet` 按章累积 String，实际只用于取 `size`；`errorDownloadMap` 无锁读 | `model/CacheBook.kt:157-160, 252-256, 190-191` | `successDownloadSet` 换 `AtomicInteger successCount`；`errorDownloadMap` 保留（重试需按章 key）但换 `ConcurrentHashMap`；`close()/stop()` 同步归零 | 需全局 grep 确认无其它读取点；`downloadSummary` 的「成功」数字语义（跨多本书累计、取消后不重复计数）要保持不变；`onPreError` 的按章重试 3 次语义必须保留 |
| P2-12 | T6 | 导出队列 `linkedMapOf` 被主线程写入、IO 协程读取/移除，非线程安全 | `ExportBookService.kt:108-112, 170-179, 92` | 改 `ConcurrentLinkedQueue` / `synchronizedMap`，或统一到 `Channel<Pair<String, ExportConfig>>(UNLIMITED)`：`onStartCommand` 中 send、`export()` 中 `for` 消费 | 需保持 FIFO 先点先导出；`export()` 用 `exportJob?.isActive` 做单任务守卫，别同时启两个；`onDestroy` 的遍历也要安全 |
| P2-13 | T6 | WebService 唤醒锁按引用计数，但 acquire 可多次、release 只有一次 | `service/WebService.kt:63-68, 130-135, 87-90, 120-123` | 改 `setReferenceCounted(false)` + 有界 `acquire(60*60*1000L)`；或保留引用计数但 `serve` 分支幂等 `if (!isHeld) acquire()`，`onDestroy` 用 `while (isHeld) release()`；`wifiLock` 同理 | 网络变化回调与 serve 分支的保活语义不能丢；`WebService.serve()` 建议加 `@Synchronized` + `isRun` 二次检查 |
| P2-14 | T7 | Glide 磁盘缓存上限 1GB + `DiskCacheStrategy.ALL` 缓存解码后大 Bitmap；`BitmapPool` 异步归还降低命中 | `LegadoGlideModule.kt:41, 43-47`；`AsyncRecycleBitmapPool.kt:19-23`；`BookCover.kt:153` | 漫画改 `DiskCacheStrategy.DATA`，`ReadMangaActivity` 维护 2~3 页 `LruCache<String, Bitmap>`；磁盘上限改按可用空间比例（如 min(200MB, 2%)）；`put` 改同步或仅对 >1MB 大图异步 | 去掉 RESOURCE 缓存后每次显示要重新解码并重新执行 `Epaper`/`Grayscale` 变换（CPU 上升），与 P1-30 冲突需折中；离线阅读需确认 DATA + 本地文件仍可用 |
| P2-15 | T7 | `FilletImageView.onDraw` 每帧新建 `Path` 并 `clipPath`（代码里显式 `@SuppressLint("DrawAllocation")`） | `ui/widget/image/FilletImageView.kt:70, 78-83, 94-96` | `clipPath` 提升为成员，在 `onLayout/onSizeChanged` 重建；或 `ViewOutlineProvider + clipToOutline` 把裁剪移到一次性 | 对照同目录 `CoverImageView.kt:38, 88-101` 已把 `filletPath` 成员化（**做对的样本**）；`clipToOutline` 在部分 API 对非矩形支持有限；尺寸变化后必须重建 |
| P2-16 | T7 | `WebtoonFrame.dispatchTouchEvent` 每个触摸事件新建一个 `Rect` | `WebtoonFrame.kt:76-84, 88-91, 37-39, 69-74` | `recyclerRect` 提升为成员，在 `onSizeChanged` 与 `onScale` 后刷新（同文件已有 `mcRect/blRect/brRect` 成员化，属遗漏） | `ev.setLocation(coerceIn(...))` 的钳制依赖命中区，缩放后未刷新会导致边缘判定错误；`inset(1,1)` 语义必须保留 |
| P2-17 | T7 | PhotoView 动画用 `View.post` 自驱动，未与 VSYNC 对齐；同帧重复 invalidate | `PhotoView.kt:862-864, 816-819, 843` | `postExecute()` 改 `postOnAnimation(this)`；`invalidate()` 改 `postInvalidateOnAnimation()`；`executeTranslate()` 判断矩阵真变化再设置 | 全项目 Grep 确认 `PhotoView` **仅**用于 `dialog_photo_view.xml`/`PhotoDialog`，不在漫画翻页高频路径，故 P2；改后需实测双击缩放/惯性回弹手感与 `stop()` 的 `removeCallbacks` 是否仍生效 |
| P2-18 | T7 | 漫画图片解密把整张响应体读成 `ByteArray`，并发预加载放大堆峰值 | `help/glide/OkHttpStreamFetcher.kt:128-137`；`utils/ImageUtils.kt:20-32`；`help/config/AppConfig.kt:749` | 加 `bytes()` 大小上限，超阈值走 `byteStream()` + 第二个 `decode` 重载；对解密类书源把 `maxPreload` 上限降到 4 | **解密规则兼容性最大风险**：现有 `imageDecode` JS 的 `result` 入参是 `ByteArray`，改 `InputStream` 会破坏已有书源，需在保持 ByteArray 语义下分块或提供兼容开关；注意 `cleanup()` 的 `responseBody.close()` 与取消 |
| P2-19 | T8 | `App.onCreate` 20+ 项后台初始化串行在**单个** `Coroutine.async` 块，任一异常被 `printOnDebug()` 静默吞掉，后续全部跳过 | `App.kt:82-90, 99-101, 103-115`；`help/coroutine/Coroutine.kt:174-183, 191-197` | 拆成多个独立 `Coroutine.async`/`launch`，每项各自 `runCatching` + `LogUtils.e`；有依赖的用 `SupervisorJob` + 显式顺序；纯 IO 清理项延后到 `IdleHandler`/WorkManager | 并行化会打破隐式顺序：`initRhino()` 依赖类加载、`LiveEventBus.config()` 需早于任何 `postEvent`、`URL.setURLStreamHandlerFactory` 必须全局仅一次且在首次 URL 使用之前；冷启动主线程已减负这点要保留 |
| P2-20 | T8 | `AppConfig` 绝大多数属性是 computed getter，每次读取都走 SharedPreferences（高频路径无内存缓存） | `AppConfig.kt:28-31, 120-124, 521-528`；`ReadMenu.kt:76-81`；`ReadBookActivity.kt:922-927, 932-941` | 只缓存高频属性（`mouseWheelPage`/`volumeKeyPage`/`volumeKeyPageOnPlay`/`keyPageOnLongPress`/`readBarStyleFollowPage`/`chineseConverterType` 等），改 `var` 字段并在 `onSharedPreferenceChanged` 补分支；批量路径在循环外取一次局部变量 | **澄清**：SP 首次加载后是内存 HashMap，单次 get 不是磁盘 IO（µs 级），收益主要是消除重复锁竞争；监听器当前只处理约 18 个 key，遗漏会导致「改了设置不生效」 |
| P2-21 | T8 | `ACache.getAsString` 每次把整篇文本转 `byte[]` 判断日期头，产生 2~3 次全量 O(n) 拷贝 | `ACache.kt:132-137, 475-477, 518-524, 536-539`；`help/CacheManager.kt:114-116` | `isDue(str)` 只取头部 32 字符判断；`clearDateInfo` 去掉 `toByteArray()` 直接检查 `str[13] == '-'`；合并两次判断；顺带修 `getAsBitmap/getAsDrawable` 的重复读盘（**当前全项目无调用点，属死代码**） | 日期头格式（13 位时间戳 + `-` + 秒 + 空格）必须严格保持；需兼容无日期头的历史缓存；在 `getAsBinary` 路径保留 `setLastModified` 的 LRU 语义 |
| P2-22 | T8 | `BackstageWebView` 每次请求新建并销毁 WebView，无实例复用/池化 | `BackstageWebView.kt:52-58, 85-88, 109-115, 125-128`；`AnalyzeUrl.kt:423-431` | 建 `WebViewPool`（容量 2~3，`appCtx` 预创建），`createWebView` 改 `pool.acquire()`，`destroy` 改 `release()` 并重置 `stopLoading/clearHistory/clearCache/webViewClient/UA/JS 接口`；`onTrimMemory` 时清空并真正 destroy | **本组改动风险最高**：WebView 与 UA/Cookie/回调强绑定，复用前必须完整重置否则书源之间串味；必须遵守「WebView 只能在主线程创建/操作」；已有 `appCtx`、`destroy()`、60s 超时与取消兜底，**不是泄漏**，只是「释放做到了、复用没做」 |

---

## 六、已做对的性能实践（避免重复投入 / 改造时必须保留）

1. **主排版异步化 + 增量产出 + 协作取消**：`TextChapterLayout.kt:100-120` 用 `Coroutine.async(IO)` 把全章排版移出 UI 线程，`Channel<TextPage>(UNLIMITED)` 逐页产出，`:234/267/321/787` 多处 `ensureActive()`；`ReadBook.kt:725-739` 边排边显示。这是阅读域未出现 P0 的根本原因。
2. **DiffUtil 后台计算 + payload 局部刷新 + 共享 RecycledViewPool**：`RecyclerAdapter.kt:156-178`（`diffJob?.cancel()` 取消堆积、`itemsSize < 2000` 关闭 `detectMoves`、500ms 超时兜底）、`DiffRecyclerAdapter.kt:23-33`、`BaseBooksAdapter.kt:16-79`、`BooksFragment.kt:110-115, 257-264`。**多数 P1 的改法是把热路径接回这套基座，而不是另起炉灶**。
3. **规则引擎三层实例级缓存**：`AnalyzeRule.kt:73-77, 462-480, 801-810` 的 `stringRuleCache`/`regexCache`/`scriptCache`（上限 16），`CompiledScript.eval` 跳过编译；`RuleAnalyzer.kt:161-165` 用 `indexOf` 而非正则切分；companion 静态 Pattern。
4. **OkHttp 全局单例 + 连接池共享 + 并发有界**：`HttpHelper.kt:50-120` `by lazy` 单例、`getProxyClient` 复用；`FlowExtensions.kt:26-34, 110-126` 的 `flatMapMerge(concurrency)`/`Semaphore`；`SearchModel.kt:47-51` 固定线程池 + `close()`；`ConcurrentRateLimiter` 按书源限流。全项目 Grep **无 `GlobalScope`**。
5. **批量写入的事务范式**：`TocViewModel.kt:45-48`、`BookInfoViewModel.kt:224-227`、`ReadBook.kt:881-883` 等 15 处 `runInTransaction { delByBook(...); insert(*toc) }`；`BookSourceDao.kt:270-337` 的批量状态变更带 `@Transaction`。恢复路径（P0-03）是唯一明显遗漏。
6. **备份/恢复的流式 IO 与线程调度正确**：`GsonExtensions.kt:115-130` 用 `JsonWriter` 逐元素写；`ZipUtils.kt:79-87, 194-200, 252-254` `withContext(IO)` + 流式压缩/解压 + zip-slip 防护；`Backup.backupLocked` 用 `withContext(IO)`。**已核对：zip 打包不在主线程**。
7. **生命周期与泄漏防护**：`ReadBookActivity.kt:351/370`、`NetworkChangedListener.kt:47/59` 成对 register/unregister；`BaseViewModel.kt:21-30` 用 `viewModelScope`（自带 `SupervisorJob`）；`ReadBook.kt:999-1024` `releaseAndCancel()`；`IntentData.kt` 容量 8 + 10 分钟 TTL + 消费即删；`LifecycleHelp.kt` 用 `WeakReference`。
8. **冷启动主线程已减负**：`App.kt:71-83` 主线程仅保留关键项，20+ 项非关键初始化整体移入后台；`AndroidManifest.xml:525-527` 移除 `EmojiCompatInitializer`；`ReadBookActivity.kt:297-305` 用 `IdleHandler` 延迟 `initData`。
9. **漫画/图片链路的正确部分**：`MangaAdapter.kt:180-193` `onViewRecycled` 时 `Glide.clear` + 移除进度监听；`BookCover.kt:163-178` 预加载用 `downloadOnly()` 且尺寸与真实加载一致；`ImageProvider.kt:52-81` BitmapLruCache 按 `byteCount` 计量并在 `entryRemoved` 中 `recycle()`；`PhotoView.kt:49-100` 把 4 个 Matrix/5 个 RectF/3 个 PointF 全部成员化（**onDraw 零分配，不是问题**）。
10. **高频回调节流与尺寸防抖**：`ReadBookActivity.kt:245-250`、`ReadView.kt:111, 718-720` 的 `throttle(200)`；`ChapterProvider.kt:962-979` 对高度连续变化做 300ms 防抖；`DetailSeekBar.kt:88-90` 只在 `onStopTrackingTouch` 触发；`CacheBook.kt:269-280` 重试硬上限 3 次 + `delay(1000)`。

---

## 七、优先级路线图

> 按「风险由低到高、依赖由少到多」分三批。每批都应独立编译 + 回归，不要把 62 条一次性塞进一个改动。

### 批次 A — Quick Wins（改动小、回归面窄，建议先做）

| 编号 | 说明 | 依赖 |
|---|---|---|
| P0-03 | 恢复备份批量事务 + HashSet 去重 | 无 |
| P0-06 | PhotoDialog 按屏尺寸 override | 无 |
| P1-14 | `List.contains` → `LinkedHashSet` | 无 |
| P1-17 | OkHttp 重试中间响应 `close()` + 退避 | 无 |
| P1-25 | `CompositeCoroutine` 完成后自移除 + `cancel()` 守卫 | 注意 `CompositeCoroutine` 是共用类 |
| P1-33 | 去掉 `patternCache`（一次性正则）或有界化 | 无 |
| P1-32 | `ProgressManager` 失败/成功/回收三处补 `removeListener` | 无 |
| P2-05 | Release 日志惰性化 | 无 |
| P2-11 | `successDownloadSet` → `AtomicInteger` | 无 |
| P2-12 | 导出队列改 `Channel` / 并发容器 | 无 |
| P1-22 | `ACache` 淘汰改 O(log n) + 死循环防御 | 与 P2-09/P2-21 同文件，建议合并成一个 PR |
| P2-06 | 缓存边界修正（LRU / 强引用 Scope / 正则缓存） | 与 P1-12/P1-13 同一 Rhino 链路，注意顺序 |
| P1-19（第一步） | 备份 JSON 去掉缩进（**只做这一步**，流式改造留到批次 C） | 需双向兼容测试 |
| P2-07（Cookie 部分） | Cookie 串按 domain 缓存（**不要**动 HTTP 缓存策略） | 无 |

### 批次 B — 主路径治理（中风险，需完整回归）

| 编号 | 说明 | 依赖 / 注意 |
|---|---|---|
| P0-01 | 书架 Flow 排序下推 SQL + debounce + 索引 | **必须**补 `AutoMigration(81→82)` + schema 导出；`fallbackToDestructiveMigration()` 会清库 |
| P0-02 | 搜索会话内缓存章节内容与命中位置 | 与 P1-06 统一 `resultCountWithinChapter` 口径；保留跳转校正兜底 |
| P1-07 / P1-08 / P1-09 / P1-11 | 书架与目录 Adapter 的 bind 内 IO、Drawable、Glide、事件索引 | 主题切换/分组改名缓存失效；`style1/BooksAdapterGrid` payload 分支补齐（P2-03） |
| P1-10 / P2-03 | 目录标题计算改可见区间 + 批量回填；书架刷新改局部 | 替换规则变更时缓存整体失效 |
| P1-03 | 翻页进度写 30s 节流 + 脏标记 + `onPause` 落盘 | 强杀进程进度恢复回归 |
| P1-20 / P1-21 | `BookHelp` 正文 Lru + 原子写；去掉图片全局 `@Synchronized` | 先修 `downloadImages` remove 竞态，否则去锁不安全 |
| P1-23 / P1-24 / P1-26 / P1-27 / P1-29 | 缓存下载与导出的并发钳制、预取、节流、取消传播 | 断点续传、进度最终值、前台服务通知必须回归 |
| P1-12 / P1-13 | Rhino 脚本编译缓存（formatJs / AnalyzeUrl.evalJS） | **作用域污染风险最高**，必须只共享不可变 prototype，逐章新建 bindings；与 P2-06 一起做 |
| P1-15 / P1-16 / P1-18 | 规则引擎解析与搜索合并的复杂度治理 | 书源 golden 用例逐字段比对 |
| P1-30 / P1-31 | 漫画滑块防抖 + 捏合去掉 requestLayout | 保留横竖屏全量刷新；缩放 0.5×/3× 边界回归 |
| P1-01 | 排版接入 `TextMeasure` + 整段 subList 复用 | 与 P1-02 同属排版链路，建议一起做 |

### 批次 C — 攻坚（高风险 / 需实测校准，建议配真机 Profiler）

| 编号 | 说明 | 依赖 / 注意 |
|---|---|---|
| P0-04 | EPUB 惰性资源 / 流式 zip + 临时文件原子提交 | 与 P1-29 的临时文件方案合并；卷目录层级与 `Images/` 路径回归 |
| P0-05 / P0-07 | 漫画长图分块解码 + Epaper 原生阈值化 | **必须联动**：override 变化会改变 Epaper 的 `outWidth/outHeight`、缓存 key 与二值化边缘；缩放高清重载需设计 |
| P0-01（增量部分） | 内容 hash + paint 版本的排版签名缓存 | 签名漏项会导致页码/书签/搜索定位偏移，回归清单最长 |
| P1-04 / P1-05 / P1-06 | 搜索侧专用文本路径、Spannable 直构、跳转位置缓存 | 位置口径必须与 `TECH_DOC.md:535` 的跳转偏移修复逐字节一致 |
| P1-19（流式部分） | 备份/恢复逐元素流式解析 | 备份格式双向兼容是硬约束 |
| P1-28 | 分割 EPUB 一次预切 + 封面复用 | 目录刷新与 `scope` 顺序假设 |
| P2-08 / P2-10 / P2-22 | Dispatcher 统一、关闭 `allowMainThreadQueries()`、WebView 池化 | 改动面极大，需分版本迁移；WebView 复用串味风险最高 |
| P2-14 / P2-18 | Glide 缓存策略与解密流式化 | 与书源 `imageDecode` JS 兼容性绑定 |

### 统一验证手段

- **埋点计数**：DAO 调用次数、`Pattern.compile`/`initStandardObjects`/`Jsoup.parse` 次数、`postEvent`/`notify()`、`handler.post`、`beginTransaction`、`getContent().readText`、`HtmlCompat.fromHtml`、`BitmapFactory.decode*`。改前/改后对比是最轻量的证据。
- **Profiler / Perfetto**：CPU 采样定位热点 self time；Memory/Allocation Tracker 看分配峰值与 GC；Systrace 看 `onBindViewHolder`、`RV OnBindView`、`Choreographer#doFrame`、`SQLite` 段与 monitor contention；`dumpsys gfxinfo framestats` 看 janky frames；`dumpsys meminfo` 看 Graphics/PSS。
- **回归基线**：项目已有 `.repro/gen_test_book.py` 与 `SearchOOMReproTest`（含 rep1~rep6），建议新增 `rep7_分页重复加载`、`rep8_跳转切换`；书源规则需准备 golden 用例；书架需 8 种排序 × 升降序 × 分组隐藏矩阵；备份需新旧版本双向恢复。
- **完成前验证**：每条优化上线前先记录改前基线，改后用同一脚本/同一本书复测，避免「看起来修好了」。

---

## 八、覆盖与限制

### 8.1 覆盖清单

| 域 | 主要覆盖 | 明确未覆盖 |
|---|---|---|
| T1 阅读核心 | `ChapterProvider`/`TextChapterLayout`/`TextMeasure`/`ZhLayout`/`TextPage*`/`ReadView`/`ContentTextView`/`ReadBook`/`ReadBookActivity`/各配置 Dialog | 翻页动画 delegate、`AutoPager`、`TextColumn.draw` 绘制细节、`ContentProcessor` 内部（由 T5 覆盖） |
| T2 搜索与大书 | `searchContent/**` 全 5 文件、`IntentData`、`ContentProcessor`、`BookContent`、`BookHelp` 入口、`RecyclerAdapter`、`ReadBookViewModel` 搜索段、`SearchMenu`、`.repro/` 测试书与 `SearchOOMReproTest` | `model/localBook/*` 内部解析、`ContentHelp.reSegment`、`ChineseUtils` 内部、`item_search_list.xml` |
| T3 书架/列表 | 书架 12 个 kt、详情 `BookInfoActivity/ViewModel`、Adapter 基类、目录/管理/搜索历史 Adapter、`CoverImageView`/`BookCover`/Glide 配置、主题色链路、`DragSelectTouchHelper`、相关 layout XML | 全项目约 46 个 Adapter 中除重点外的 `rss`/`source`/`search`/`manga`/`replace`/`dict` 等（Grep 扫描未逐个打开） |
| T4 规则与网络 | `analyzeRule/**` 全 7 文件、`webBook/**` 全 6 文件、`help/http/**` 全 8 文件、`JsExtensions`、`ConcurrentRateLimiter`、`modules/rhino/**` 调用链 | `BackstageWebView` 完整 WebView 加载（T8 覆盖）、`SSLHelper`、`help/glide` loader 内部 |
| T5 数据库/备份 | `AppDatabase`/`DatabaseMigrations`、`Book`/`BookChapter` 实体、20 个 DAO、`Backup`/`Restore`/`BackupConfig`/`ImportOldData`、`ACache`/`GsonExtensions`/`ZipUtils`、`BookHelp`、`CacheManager` | 4 个简单 CRUD DAO 未逐行、`WebDav.kt` 完整实现、`DB_DOC.md` 等文档（结论一律以代码为准） |
| T6 缓存/服务 | `CacheBook.kt` 全文、11 个 service 中 5 个通读 + 6 个关键片段、`help/coroutine/**`、`FlowExtensions`、`EventBusExtensions`、`CacheActivity/Adapter/ViewModel` | 朗读三服务完整状态机、`AudioPlayService` 媒体会话、`HttpServer`/`WebSocketServer` 内部 |
| T7 漫画/图片 | `ui/book/manga/**` 全主链、`ui/widget/image/**`（含 `PhotoView` 1260 行）、`help/glide/**`、`ImageProvider`/`BitmapUtils`/`ImageUtils`、`PhotoDialog`、相关 layout | 纯数据类/配置类、`photo/{Info,RotateGestureDetector}`、`FilePathLoader` 等 ModelLoader 内部 |
| T8 启动/全局 | `App.kt`/`AppConfig.kt`/`ACache.kt`/`IntentData.kt`/`AndroidManifest.xml`/`Coroutine.kt`/`ProgressManager`/`ContentProcessor`/`BackstageWebView`/`LifecycleHelp`/`BaseViewModel` 全文，静态容器全量 Grep | `base/**` 除 `BaseViewModel` 外的 Activity/Fragment 基类、`constant/**` 逐文件、其余 `utils/**`、`service/model` 非热点逻辑 |

### 8.2 去重与前提校准

- **合并 1 处重复**：T3 的 P0「书架 Flow 全表重算」与 T5 的 P1「书架 Flow `SELECT *` + 内存排序」是同一问题，合并为 **P0-01**，章节引用两个域的证据。
- **关联但保留**：P0-02（搜索分页重复读盘）与 P1-20（`BookHelp` 无缓存 readText）同链路不同层次；P1-03（每翻页 DB 写）与 P2-10（`allowMainThreadQueries`）相关但不同；P0-05 与 P0-07 共享 override 尺寸但分别是解码策略与变换算法。这些在改法中互相引用，实施时注意联动。
- **前提校准**：项目笔记中的「Rhino 禁 ES6」与代码不符，`modules/rhino/.../RhinoScriptEngine.kt:323-324` 实际为 `Context.VERSION_ES6` + `setInterpretedMode(true)`。本报告以代码为准，未据此推导 ES5 特有结论。
- **已修复项核实**：全文搜索专项（多关键字缓存 / 20000 上限 / IntentData TTL / largeHeap / 跳转偏移校正等 11 项）、`TagSelectDialog` 背景 lazy 复用、备份入口改动，各子代理均逐条确认仍在，**未当作新发现**。

### 8.3 限制（务必阅读）

1. **纯静态审查**：未编译、未运行、未抓 Systrace/Perfetto/Heap Dump、未做真机基准。所有「数量级」「耗时」「MB」「次数」均为基于代码复杂度的**推算**，报告中已逐条标注「待运行态验证」，不能当作实测数据引用。
2. **未验证触发概率**：`threadCount=999`、`splitLongChapter=false 的 20MB 单章`、书源 `jsLib` 为空的比例、`ACache` 死循环触发条件、`WakeLock` 重复 acquire 频次等，均只证明「代码路径成立」，不证明「线上高频发生」。
3. **框架层行为为推断**：Glide `DownsampleStrategy` 对 `SIZE_ORIGINAL` 的换算、activeResources 弱引用是否让 colorFilter 分支免于重解码、OkHttp 5.3.2 Dispatcher 默认值、Room invalidation tracker 的观察者活跃状态等，属 Android/第三方库实现推断，需运行态确认。
4. **未覆盖的模块**：见 8.1 表格第三列；`modules/` 下除 rhino 外的模块、JNI/C++ 层、Gradle 构建配置、资源压缩与 R8/ProGuard 规则均未审查。
5. **本次同步异常**：`git pull` 因代理 502 / OpenSSL `unexpected eof` 未连上远程；`git status -sb` 显示 `master` 与 `origin/master` 无 ahead/behind，本地 `af5ef4d7e` 视为同步基线。若远程此后有新提交，报告中的行号需重新核对。
6. **未改任何代码**：本报告是建议清单，不是补丁。任何一条落地都应另走「规格 → 计划 → RED-GREEN 测试 → 编译 → 提交」流程，并遵守项目「纯文档改动不编译、不构建」的约定。

---

## 附录 A：编号索引

| 编号段 | 域 | 条数 |
|---|---|---|
| P0-01 ~ P0-07 | 跨 T2/T3/T5/T6/T7 | 7 |
| P1-01 ~ P1-03 | T1 阅读核心与分页 | 3 |
| P1-04 ~ P1-06 | T2 全文搜索与大书 | 3 |
| P1-07 ~ P1-11 | T3 书架/列表/UI 渲染 | 5 |
| P1-12 ~ P1-18 | T4 规则引擎与网络 | 7 |
| P1-19 ~ P1-22 | T5 数据库/持久化/备份 | 4 |
| P1-23 ~ P1-29 | T6 缓存下载与后台服务 | 7 |
| P1-30 ~ P1-31 | T7 漫画/图片/自定义 View | 2 |
| P1-32 ~ P1-33 | T8 启动/全局/内存泄漏 | 2 |
| P2-01 ~ P2-22 | 全部 8 域 | 22 |

## 附录 B：过程文件

- `.workbuddy/perf-audit/DESIGN.md` — 已确认的设计规格（目标/非目标、备选方案取舍、六维检查表、严重度、证据标准、模块划分、验收标准）
- `.workbuddy/perf-audit/PLAN.md` — 实施计划（T1~T8 任务卡 + T9 两段式评审 + T10 汇总 + T11 收尾）
- 各子代理原始报告（含完整证据代码块与覆盖说明）未落盘，结果已并入本文档；如需逐条复核完整代码片段，可按「位置」字段直接 `Read` 对应文件行段。

---

**报告状态**：已完成审查与两段式评审；未改业务代码、未编译、未提交。后续可选：① 把指定编号转成实施计划并逐项实施（走 TDD + 编译 + 提交）；② 把本报告提交入库；③ 挑 P0 项配真机 Profiler 复核收益。

