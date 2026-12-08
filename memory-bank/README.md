# memory-bank — 跨会话知识库（Cline 开工必读 / 收工必写）

> 目的：**同一个坑不查第二遍。** 已经定位清楚的问题、踩过的坑、做过的技术决策全部沉淀在这里；
> 配合 `.clinerules` 强制 Cline 每次任务开始读取、任务结束回填，跨会话复用，不再重复扫描老问题。
>
> 建立：2026-09-22　维护：Cline 每次任务自动更新　编码约定：UTF-8（无 BOM）+ CRLF（与 README/.clinerules 一致）

## 1. 固定文件（不要再加层级/新分类，加条目即可）

| 文件 | 内容 | 什么时候写 |
| --- | --- | --- |
| `README.md` | 本协议 + 「症状 → 条目」快速索引 | 每次新增条目时同步更新索引（§4） |
| `issues-solved.md` | **已排查问题**：症状 → 根因 → 证据 → 修法 → 复发判据（`ISSUE-nnn`） | 一个「卡住/失败/异常现象」被定位清楚之后 |
| `pitfalls.md` | **踩坑记录**：本机环境 / 工具链 / 命令语法陷阱（`PIT-nnn`） | 踩到一次就记，不管问题最终有没有修好 |
| `decisions.md` | **技术决策**（ADR 风格：背景/决策/理由/备选/影响，`ADR-nnn`） | 做了取舍、定了方案，或明确「决定不做」时 |

## 2. 开工协议（每个任务都要做，不许跳）

1. **先读本文件**（索引见 §4），再按任务关键词**去库里查**：命中就**直接复用结论**，不要重新排查。
2. 检索词优先级：报错原文 / 退出码 → 文件名·命令（`build.bat`、`build_pub_get.ps1`…）→
   症状词（卡死、挂死、黑屏、秒完、闪退、OOM、跳过、静默）→ 模块名（构建、播放器、导出、导入）。
   检索方式：**优先用 `read_files` 把 4 个文件整篇读**（合计约 50KB，最可靠）；
   `search_codebase` 在本仓库经常 30s 超时、cmd 的 `findstr` 搜中文关键词会**假阴性**，
   两者都只能当辅助（详见 `PIT-019`）。
3. 任务涉及的文件/现象若已有条目：**先按条目的结论执行**；只有当"当前现场证据"与条目矛盾时，
   才重新排查，并在同一轮内**更新该条目**（写清新证据）。
4. **老问题复发**：先跑条目里的「复发判据」（一条命令定论），确认后**更新原条目**（最近复核 + 新证据），
   **不要新建重复条目**。
5. 若条目给的是「已规避」而不是「已修复」，说明根因不可控（例如本机 WMI）：不要试图"真正修好"，
   按规避手段走即可。

## 3. 收工协议（每个任务结束前）

- 本次**定位清楚的问题** → 追加到 `issues-solved.md`；老问题复发 → 更新原条目。
- 本次**踩的坑**（命令语法、编码、工具怪癖、误判、被工具打断） → 追加到 `pitfalls.md`。
- 本次**做的取舍**（选型、方案对比、明确不做的范围） → 追加到 `decisions.md`。
- **没定位清楚的不许写成结论**：可以建条目但 `状态: 未定位`，并写清已知证据与下一步验证方法。
- 更新 §4 索引表（新条目必须能被关键词检索到）。
- 不写 token / 密钥 / 私密凭据；本机固定工具路径（`D:\Tools\DevTools\...`）可以写。
- 条目里优先写「复发判据」和「反例/易误判」——这两栏才是省时间的地方。

## 4. 症状 → 条目 快速索引

| 现场现象 / 报错 | 去看 |
| --- | --- |
| 构建「卡住不动」：日志 0 字节、CPU 0%、进程杀不掉 | `ISSUE-001`（WMI 挂死）、`ISSUE-002`（看门狗） |
| 构建 20 秒内就失败、`build_full.log` 写 `[错误] WMI 无响应` | `ISSUE-001`（复测要放独立窗口） |
| 构建跑了约 2~5 分钟失败、`daemon disappeared` + `android\hs_err_pid*.log` | `ISSUE-004`（R8 提交内存耗尽，`MEM OK` 不代表安全） |
| `build.bat` 报「判定卡死」，`build\pub_*.log` 0 字节 | `ISSUE-002`、`PIT-011` |
| `scripts\build_*.ps1` 全部报「未找到 / 跳过」 | `ISSUE-011`（路径不同步） |
| `pubspec.yaml` 版本号没变、`.BUILD_NUM` 却涨了 | `ISSUE-005`（`.BUILD_NUM` 已于 2026-10-07 移除） |
| 版本号格式为什么是 `1.0.59` 而不是 `1.0.30+59` / APK 命名 / 谁负责 versionCode | `ADR-026` |
| 装 APK 报 `INSTALL_FAILED_VERSION_DOWNGRADE`、`aapt2` 看到 `versionCode='1'` | `PIT-027`、`ADR-026` |
| Gradle 守护进程消失 / `hs_err_pid*.log` / `OutOfMemoryError (arena.cpp)` | `ISSUE-004` |
| Gradle：`Unresolved reference 'extraGenSnapshotOptions'` | `ISSUE-012`（已修复）、`ADR-018` |
| 构建失败但根目录还留着旧 APK，易被当成成功 | `ISSUE-007` |
| VLC 引擎黑屏/纯色，ExoPlayer 引擎正常 | `ISSUE-008` |
| 视频点开「秒完」、自动跳到下一项 | `ISSUE-009` |
| VLC 引擎下 viewer / 可见库预览**永远转圈**（`PlayerScreen` 正常） | `ISSUE-014`、`ADR-017` |
| `flutter analyze` / `dart analyze` 好像卡住、读不到结果 | `PIT-020`、`PIT-018`、`PIT-014` |
| 等待/轮询命令被提前掐断、状态文件没生成 | `PIT-021`、`PIT-009` |
| 仓库根冒出一堆 `*.txt` / `_*.ps1` 临时产物 | `PIT-022`、`ADR-019`（统一放 `tmp\`） |
| 临时文件/中间产物该放哪、怎么清 | `ADR-019`、`.clinerules/tmp-files.md` |
| 某些视频在应用里永远是图片 / 打不开 | `ISSUE-010` |
| `powershell -Command` 无输出、退出码 786 | `PIT-001` |
| `.ps1` 中文乱码 / 语法错误 | `PIT-002` |
| 批量替换把文件改坏（字符被换掉 / 前后缀重复） | `PIT-003`、`PIT-004` |
| 终端抓不到命令输出 / 多条命令互相打断 | `PIT-008`、`PIT-009` |
| `git push` 后输出文件是空的 / 后续输出文件报 ENOENT / `ls-remote` 报 Could not read（以为推送失败） | `PIT-008`（复核 2026-10-07：命令还在跑 / SSH 假失败，再读一次、隔几秒重试） |
| 日志里的中文变成 `?` 或乱码 | `PIT-010` |
| 查内存 / 进程时 PowerShell 挂死 | `PIT-011` |
| Gradle `--offline` 报「缺少依赖」 | `PIT-013` |
| Flutter 工具不可用时仍要校验 Kotlin 改动 | `PIT-014` |
| 要校验 Dart 改动但 `dart analyze` 挂死 | `PIT-015` |
| 「脚本为什么放这儿 / 为什么这么写」 | `decisions.md`（`ADR-001` 起） |
| 按关键词搜不到库里的条目 / 搜索工具超时 | `PIT-019`（改用 `read_files` 整篇读） |
| 读构建日志看不到最新内容、以为卡住了 | `PIT-018`（读 `build_exit.log` 判断）、`ISSUE-002`（0 字节才是真卡死） |
| app 日志里"上一段停在正常行、下一段就是新 session"（进程消失、零错误行） | `ISSUE-015`（进程级崩溃）、`ADR-020` |
| 快速切片时偶现崩溃 / `VlcPlayerHandler` / `密册_crash_*.txt` | `ISSUE-015`、`ADR-020` |
| 改 VLC/ExoPlayer 回调、要不要加身份校验 | `ADR-020`、`ISSUE-015` |
| 临时 ps1 输出莫名"0 行 / 0 命中"（脚本里有中文路径） | `PIT-002`（复核 2026-09-22） |
| 构建失败后立刻重跑却没反应、日志里一堆 `StreamWriter` 异常 | `PIT-023`（旧窗口锁着 `build_full.log`） |
| 怎么给 `main` 留快照、`dev` 怎么提升进 `main`、什么时候提交版本号 | `ADR-021` |
| VLC 引擎下画面只显示「一小块」/ 被裁（非 16:9 的片子，如竖屏 720x960） | `ISSUE-016`、`ADR-022` |
| 长按菜单两条「内部播放」在设置=libVLC 时变成同一个引擎（重复项） | `ISSUE-017`、`ADR-023` |
| VLC 几何：为什么必须"先探测尺寸再挂 vout"、能不能事后改缓冲区 | `ADR-022`、`ISSUE-016` |
| 长按视频的「打开方式」里怎么选引擎 / 只给这一条换引擎 | `ADR-023` |
| 长按菜单里两条「内部播放」引擎写死（不随设置变、避免重复项） | `ADR-023`（修订） |
| `findstr` 文件名带通配符又被引号包住 ⇒ 0 命中（假阴性） | `PIT-024`、`PIT-019` |
| 终端回显里中文像乱码/错字，其实文件是好的 | `PIT-025` |
| 首次构建（无 `.dart_tool`）时 `pub get` 长时间"日志无增长" | `PIT-026`、`ISSUE-002` |
| 「左滑露出操作/删除按钮」怎么实现、覆盖哪些相册 | `ADR-024`（修订：私密相册 + 可见库） |
| 视频长按弹框里没有「选择」项了 / 滑出的「操作」按钮为什么是进多选 | `ADR-024`（修订）、`ISSUE-017` |
| 收起时还能看见底层的操作/删除按钮（列表模式透出） | `ADR-024`（修订 ③：Opacity + 底层背板） |
| 给滑出按钮改布局时为什么不能用 `Align` | `ADR-024`（修订 ③：列表高度无界，必须 `Positioned`） |
| 只想校验 Dart 改动有没有语法错（`dart analyze` 挂死时） | `PIT-014`（复核 2026-10-07：`dart format` 可用） |
| `'...\bin\dart.exe' is not recognized` / 找不到 dart.exe | `PIT-014`（路径为 `bin\cache\dart-sdk\bin\dart.exe`） |
| 视频进度条时间显示（左=进度、右=总长；横屏也要）在哪改 | `ADR-025` |
| 手机插上后 `adb devices` 一直为空（华为/鸿蒙设备） | `ISSUE-018`（纯血鸿蒙走 HDC，不暴露 ADB 接口） |
| HarmonyOS 7 手机装不了 APK / `hdc` 在哪儿 / `hdc install` 报不支持 | `ISSUE-018`（只收 `.hap/.hsp/.app`） |
| Cline 要不要自己跑构建 / 能不能跑 `build.bat` | `ADR-027`（默认不跑，构建由用户手工执行） |
| 不跑构建的前提下「改完怎么自测」 | `ADR-027`、`PIT-014`（`dart format` + `dart analyze` 按文件跑） |
| 播放区「右滑快进 / 左滑快退」怎么接、为什么只加在 `PlayerScreen` | `ADR-028` |
| 设置里的「跳转步长（原『双击跳转』）」秒数以前对播放**没有任何影响** | `ISSUE-019`（现在它就是滑动一档的秒数） |
| `dart format --set-exit-if-changed` 对本仓库**任何** Dart 文件都报 `Changed` | `PIT-014`（复核 2026-10-07：工作区 CRLF + 新格式化器 tall style） |
| 改文档后**下一节标题莫名消失**（替换式编辑把锚点行吞了）/ 两行被**粘成一行** | `PIT-028`（复核 2026-10-10：`new_text` 必须原样带回 `old_text` 每一行含行尾） |
| 构建日志 `W drift_dev … This parameter should be a simple class name`（构建仍打印"成功"） | `ISSUE-020`（外键被静默丢弃）、`ADR-029` |
| 构建日志 `W SDK language version 3.13.0 is newer than analyzer language version 3.12.0` | `ADR-029` ③（仅提示，不处理） |
| 改 `pubspec.yaml` 的 dev 依赖 / 跑 `flutter pub upgrade` 前要判断 analyzer 会不会被抬上去 | `ISSUE-020`、`ADR-029` |
| Cline shell 里 `flutter` 不在 PATH / `start … cmd /c "…嵌套引号…"` 报「命令语法不正确」 | `PIT-029` |
| 推送 git 该推哪些分支 / 能不能 `git push --all` / 一条命令推多个分支 | `ADR-030`（只推当前分支）、`ADR-021`（发版时的分支对齐） |
| 左右滑动快进/快退「没生效」（查看器 / 可见库预览 / 播放列表页三处都要） | `ISSUE-021`（三界面共用 `VideoSwipeSeekLayer`）、`ADR-028`（两次修订） |
| 视频播完后拖进度条回开头：不播放、进度条自己弹回结尾 / `VDIAG[dart-position-stall] position stuck` | `ISSUE-022` |
| 「播完后重播」为什么要重建播放器 / 能不能用 `seekTo(0)+play()` 或原生 `stop()+play()` 复活 | `ISSUE-022`、`ADR-031` |
| 单击打开的视频播完会**自动切下一个**（想停在最后一帧）/ 哪个入口还保留连播 | `ADR-032`（只有 `PlayerScreen` 连播） |
| 「循环播放」开关为什么看不到效果（其实是空操作） | `ADR-032`（影响 / 已知限制） |
| 打开视频进度条**一上来就在结尾** / 点开"秒完"自动跳下一个（随机复现，8 次里 3~4 次） | `ISSUE-023`（`VDIAG[spurious-end]`；原生根因未定位，应用层自愈） |
| 怎么判断"真的播完" vs 起播就报结束（`STATE_ENDED` 的 position 是自己打印的 duration） | `ISSUE-023` |
| `read_files` 读同一文件的局部行范围回 `[outdated - see the latest file content]`（拿不到内容） | `PIT-030` |
| 一条命令里嵌套第二个 `powershell -Command "...$l[...]"` 报 `Missing type name after '['`（`$l` 被外层展开） | `PIT-030` |
| `looksEncrypted()` 用 `readAsBytesSync()` 读整个文件 → 大文件 OOM | `PIT-031`、`ISSUE-024` |
| `_resolveDisplayPath` 返回 `Future<String>` 强行兜底密文路径 → 播放器崩溃 | `PIT-032`、`ISSUE-024` |
| 加密文件打不开/播放器黑屏/批量加密死机 | `ISSUE-024`、`ADR-033`（加密架构） |
| 两个界面的三个点菜单（`PopupMenuButton`）长得一样，改功能只改了其中一个忘了另一个 | `PIT-033`、`ADR-024` |
| 密码/图案/指纹解锁后加密文件仍然打不开 | `ISSUE-024`（KEK 未加载 / 竞态注入） |
| 加密/还原过程中进程崩溃 → 文件永久消失 | `PIT-034`（非原子文件替换：delete-then-rename） |
| 首次设置密码后索引的文件没被加密 / KEK 为什么是 null | `ISSUE-024`⑤（setupPattern/setupPin 没派生 KEK） |
| 打开加密图片短暂花屏 / 闪一下再正常 | `ISSUE-024`⑥（_mediaPage 密文竞争） |
| 改完密码后所有加密文件都打不开了 | `PIT-036`、`ADR-034`、`ISSUE-025`（DEK 旋转缺失） |
| 忘记密码走系统恢复后加密文件全没了 | `PIT-036`、`ISSUE-025`④（recovery 无警告） |
| 相机拍的 JPEG 导入后迟迟不自动加密 | `PIT-035`（EXIF JPEG 误判为已加密）、`PIT-048`（3 字节魔数被判"已加密"） |
| 加密图片解密失败后画面永远转圈 | `PIT-037`（_resolveDisplayPath null → spinner） |
| 指纹"无法解锁"：弹窗验证通过却不解锁、也无任何提示 | `ISSUE-028`、`PIT-049`、`ADR-035` |
| 指纹弹窗不出现 / 设置页指纹开关灰掉 | `ISSUE-028`（判据：日志 `biometric status:` / `biometric hw:` 行） |
| 锁屏只清内存 KEK、要不要把 secure storage 后端统一 | `PIT-049`、`ADR-035`（**不要**改后端） |
| 按 `audit-tracker.md` 里的 `PIT-0xx` 去 `pitfalls.md` 搜不到（编号整体偏移） | `PIT-047` |
| 「加密已有文件」批量加密总有失败项 / MP4、MOV、HEIC 永远不被加密 | `PIT-050`、`ISSUE-029`① |
| 批量加密或导入后文件再也解不开（DEK 丢失） | `PIT-051`、`PIT-044`、`ISSUE-029`②③ |
| 还原/导出到相册后文件打不开（密文被搬出保险库、DEK 随行删除） | `PIT-052`、`ISSUE-029`④ |
| 大文件解密偶发"认证失败"、0 字节文件解不开 | `PIT-053`、`ISSUE-029`⑥ |
| 加密视频点"外部播放器"打不开 / 播放列表页黑屏 | `ISSUE-029`①（R11 已修：PlayerScreen 接解密层）、`ADR-036` |
| 保险库里的加密文件没有缩略图、每次启动都在白跑重试 | `ISSUE-029`②（R11 已修：取帧前先解密）、`ADR-036`③ |
| 备份出来的加密文件恢复后不可读（备份不含 DEK） | `ISSUE-029`③（R11 已修：manifest 带 `encryptionSalt` + `encryptedDek`）、`ADR-036`④ |
| 导出/备份要不要带加密密钥、salt 能不能覆盖本机 | `ISSUE-029`③、`PIT-054`（只在缺失时采用备份 salt） |
| 批量加密"大量失败"、部分图片变 0 字节 / 文件消失（同一文件被并发加密） | `ISSUE-030`、`PIT-055`、`PIT-056` |
| 加密后媒体在网格/查看器一片黑（0 字节文件，或密文但 DB 无 DEK） | `ISSUE-030`、`ISSUE-029`① |
| 指纹解锁无效、日志 `Biometric OK but no persisted KEK` | `ISSUE-031`、`PIT-057`、`ISSUE-028` |
| 对话框里的"一次性任务"被重复启动 / 并发处理同一批文件 | `PIT-055` |
| 加密中途留下 `*.enc_bak` / `*.enc_tmp*`，能否救回原文件 | `ISSUE-030`（启动自愈）、`PIT-056` |
| 加密/导入期间屏幕不希望熄灭（长任务被锁屏打断） | `ADR-037`（`holdScreenOn`/`releaseScreenOn` 仲裁） |
| 屏幕一直不灭（常亮泄漏）/ 播放器与长任务互相覆盖常亮 | `ADR-037`（holder 集合 + 必须成对释放） |
| app 在批量加密大视频时崩溃（`密册_crash_*.txt` 里 `OutOfMemoryError` + `OpenSSLAeadCipher`） | `ISSUE-032`、`PIT-058`、`ADR-038` |
| 密文为什么带 `PRV2` 头 / 旧密文（v1）还能不能解 | `ADR-038`（新写 v2，v1 只读兼容） |
| 解密大文件报 `out of memory`（旧格式 v1 的大文件） | `ISSUE-032` 遗留段（重启后立即解密并重新加密） |
| 手动跑 Gradle 单任务校验 Kotlin（`gradlew` 报找不到 / 开始下载 gradle-9.3.1） | `PIT-013`、`PIT-059` |
| 「加密已有文件」几千个文件太慢（进度 1 项 1 格，要几十分钟） | `ISSUE-033`、`ADR-039`、`PIT-060` |
| 给批量任务加了 Dart 并发却不见提速（原生线程池才是天花板） | `PIT-060`、`ADR-039`、`ISSUE-033` |
| 批量加密每次只剩同一个文件失败、日志有 `ENAMETOOLONG` | `ISSUE-034`、`PIT-061`、`ADR-040` |
| 新建临时/中间文件名能不能拼在媒体名后面（255 字节上限） | `PIT-061`、`ADR-040`、`ISSUE-034` |
| 幻灯片（播放列表页）里加密图片一片黑、日志 `Invalid image data` | `ISSUE-035`、`ADR-036` |
| 重装后想用旧密钥解密 / 导出导入密钥 / 导入后仍然解不开 | `ISSUE-036`、`ADR-041` |
| 密文文件名仍带原扩展名（被"按扩展名扫描"的程序认出）/ 只想补做文件名加密 | `ISSUE-038`、`ADR-042`、`PIT-063` |
| 重命名"已被 DB 引用的媒体文件"（改名迁移/整理） | `PIT-063`、`ISSUE-038` |
| 改过密码/图案后旧密钥包还能用吗（导入被拒绝） | `ISSUE-036`、`ADR-041`、`ADR-034` |
| 密钥包 / 密文容器 v1·v2 / 备份 manifest 各是什么版本 | `ADR-041`、`ADR-038`、`ISSUE-029`③ |
| 想"解密所有文件"（与"加密已有文件"相反）/ 只恢复文件名 | `ISSUE-039`、`ADR-043` |
| 有文件"记录了已加密但其实是明文"、打不开；要清除失败记录 | `ISSUE-039`、`ADR-043`、`PIT-064` |
| 双向批量操作该把崩溃窗口放在哪一侧（加密↔解密） | `PIT-064`、`PIT-051` |
| 导入私密相册后文件名还是原名/带扩展名（想导入即加密文件名） | `ISSUE-040`、`ADR-042` |
| 换了 vault 命名规则后重装恢复"少了一部分文件" | `PIT-065`、`ISSUE-040` |
| 日志报 `Bad state: Vault backup dialog requires an operation state` | `ISSUE-037`（已定位·未修） |
| 导出/导入加密密钥：重装后文件名丢了、密文打不开（只有 KEK） | `ISSUE-049`、`ADR-047`（SQLite v2 包带 DEK + 文件名映射） |
| 密钥包 `.db` 里有哪些表 / 以后加字段怎么演进 / 为什么不用 JSON | `ADR-047`、`ISSUE-049` |
| 用管道对比 `dart format --output=show` 报出一大片中文差异（假阳性） | `PIT-076`、`PIT-069` |
| 改完代码 diff 突然几百行、找不到自己的改动（老文件被重排） | `PIT-062` |
| 取消隐藏失败 / 「图片到了相册却显示失败」/ 相册里冒出打不开的文件 | `ISSUE-041`、`PIT-052`、`ISSUE-029`④ |
| 取消隐藏只看到「失败 M 项」，日志里查不到任何原因 | `ISSUE-041`（本轮补的 3 处日志点） |
| 私密网格每十几项一个黑缩略图 / 加密项没有海报 / 缩略图还是旧的 | `ISSUE-042`（未定位）、`ISSUE-029`②、`PIT-049` |
| `dart format --set-exit-if-changed` 报某文件 Changed，想确认是不是自己改脏的 | `PIT-066` |
| 取消隐藏为什么"宁可不搬"、为什么不自动清 DEK、缩略图缓存版本号怎么用 | `ADR-044` |
| 个别图片「隐藏进库后打不开、导出到相册却正常」 | `ISSUE-043`、`PIT-067`、`ISSUE-039` |
| 日志出现 `Kept saved DEK` / `decrypt failed … header=` | `ISSUE-043`（本轮新增的诊断点） |
| BMP / TIFF 等非常见格式进库像密文（加密被拒、DEK 白留） | `ISSUE-043`、`PIT-067`、`PIT-050` |
| 取消隐藏只报「失败」/ 日志 `Authentication failed` + `Kept saved DEK` 同现 | `ISSUE-044`（DEK 与文件内容不匹配）、`ISSUE-041` |
| 相册里文件打不开，想「选中文件 → 加解密修复」试解 / 修复到底做了什么 | `ISSUE-044`、`ADR-045` |
| 想给某个文件补/去掉加密记录（单文件，而不是批量设置项） | `ISSUE-044`、`ADR-045` |
| `type <日志> \| more` 把终端占住、后续命令被掐断 | `PIT-068` |
| `git diff --no-index --stat` 重定向后读到的文件是空的 | `PIT-069` |
| ADB 拉设备日志后不清理 ⇒ 下次新旧混杂 / ADB 路径/日志路径速查 | `PIT-070` |
| `adb` 不在 PATH / PowerShell 里不知道怎么调 | `PIT-071`（ADB 全路径 + call 运算符） |
| `adb logcat` 抓不到 app 日志 / 排查时拿不到业务错误 | `PIT-072`（日志在文件系统，不走 logcat） |
| 构建打印 `√ Built …app-release.apk` 却报「构建失败！Flutter exit code=-196608」 | `ISSUE-045`、`PIT-073`、`PIT-074` |
| 构建成功但根目录没生成 `privi-<版本>.apk` / 没发布 Release | `ISSUE-045`、`ISSUE-007` |
| 日志 [4/7] 段出现 `to the -File parameter does not exist` | `ISSUE-045`、`PIT-073` |
| 批处理 `shift` 之后 `%~dp0` 指到当前目录（工具脚本找不到） | `PIT-073`、`ISSUE-045` |
| `( )` 块内 `%ERRORLEVEL%` 取到旧值（假成功 / 假失败） | `PIT-007`、`ISSUE-045` |
| 构建日志冒出 `'xxx' is not recognized …` 碎片（注释行被切半） | `PIT-075`、`ADR-046` |
| `build.bat` 什么时候用 `SCRIPT_DIR` / `!ERRORLEVEL!` / 硬失败 | `ADR-046` |
| 视频底栏「循环播放」点了没反应（viewer / 可见库预览单视频不循环） | `ISSUE-046`、`ADR-031` |
| VLC 引擎进度条一打开就满格、不随播放变化（`VDIAG[dart-position-stall]` 且 position=duration） | `ISSUE-047`、`ISSUE-009`、`ISSUE-023`（区分） |
| 同一文件 exo 引擎正常、vlc 引擎进度条卡住（两引擎位置口径不一致） | `ISSUE-047` |
| 循环/打开视频后画面不刷新、一直显示沙漏（转圈）图标，点一下才出现 | `ISSUE-048`、`PIT-033` |
| 有缩略图/播放区的视频"沙漏不消失"、日志里没有 `Native value changed` | `ISSUE-048` |
| 项目知识该记在哪 / 为什么不能写用户记忆库 / 叫「保险库」还是「私密库」 | `ADR-048`、`AGENTS.md`「跨会话知识记录约定」 |
| 导入导出为什么只有一个入口 / 数据文件里有什么 / 为什么不含媒体文件 | `ADR-049` |
| 导入密钥提示「本机已有自己的密钥」/ 文件不知道用哪把密钥解密 / 空白关系怎么补 | `ADR-050` |
| 怎么并排使用多个保险库 / 旧手机目录迁移顺序 / 添加目录被拒 | `ADR-051` |
| 跨手机迁移「先导入数据、后拷媒体」后私密库是空的 / 拷贝进来的密文打不开 | `ISSUE-050`、`ADR-052` |
| 添加保险库目录后要不要「扫描孤立隐藏文件」/ 导入过的旧媒体记录怎么补回来 | `ISSUE-050`、`ADR-052` |
| 跨设备导入后 `encryption_key_id` 为空、DEK 被本机默认密钥盖章 | `ISSUE-050`（根因③）、`ADR-050` |
| 导入「保险库数据」会不会覆盖本机已添加的保险库路径 | `ADR-052`（④）、`ISSUE-050` |
| 用 editor 改完文件后 git 警告 `LF will be replaced by CRLF` / 状态一片 M | `PIT-077` |
| 「保险库数据」导出的是 JSON 还是 SQLite / 数据文件叫什么 / 旧 `privi_manifest.json` 还能导入吗 | `ADR-053`、`ADR-049`、`ADR-052` |
| 手写 SQL（`db.prepare` + `execute`）怎么在真机前静态校验 / `dart analyze` 通过但 SQL 是错的 | `PIT-078` |
| 导入的保险库数据在媒体没拷齐时怎么办 / 只有确认存在的文件才显示在私密相册 | `ADR-054`、`ADR-052`、`ISSUE-050` |
| 「保险库数据管理」入口 / 手动关联保险库路径 / 重新扫描 / 移除导入数据 / 缺失标记 | `ADR-054` |
| 视频双击暂停/继续、上滑加音量下滑减音量怎么实现 / 调的是播放器音量 | `ADR-055`、`ISSUE-021` |
| 左右滑快进偶尔变成上下滑调音量 / 横竖滑方向误判怎么调阈值 | `ISSUE-051`、`ADR-055`（修订 2026-12-08） |
| 相册列表要显示文件大小 / 名称太长被截断（中间省略） / 可见库大小从哪来 / 格式化口径统一在哪 | `ADR-056` |
| `dart run build_runner` / `dart pub deps` 挂死、输出 0 字节（codegen 不可用） | `PIT-079`、`ADR-054` |
| `git push` 报 `Could not read from remote repository` 但 `ssh -T git@github.com` 认证正常 | `PIT-080`（`~/.ssh/config` 走 `ssh.github.com:443` 被 reset；改走 `github.com:22`） |



## 5. 条目模板（照抄，不要自由发挥）

**issues-solved.md**

```
## ISSUE-nnn <一句话现象>
- 状态: 已修复 | 已规避 | 未修复（待决）| 未定位
- 症状 / 现场: <看到什么，日志最后一行是什么>
- 复发判据: <一条命令 + 期望输出/退出码，5 秒定论>
- 根因: ...
- 证据: <日志原文 / 文件:行 / 命令输出>
- 修法: <改了哪个文件，怎么改；或规避手段>
- 反例 / 易误判: <曾经误判成什么>
- 相关文件: ...
- 首次记录: YYYY-MM-DD ／ 最近复核: YYYY-MM-DD（结果）
```

**pitfalls.md**

```
## PIT-nnn <一句话坑>
- 触发条件: ...
- 错误现象: ...
- 正确做法: <可直接复制的代码/命令>
- 反例（别这么写）: <代码/命令>
- 自检: <怎么确认自己没踩>
```

**decisions.md**

```
## ADR-nnn <决策标题>
- 日期 | 状态: 已采纳 | 已废弃（被 ADR-xxx 取代）| 待决
- 背景: ...
- 决策: ...
- 理由: ...
- 备选与为何不选: ...
- 影响 / 约束（后续改动必须注意）: ...
```

## 6. 与 `docs/HANDOFF-*.md` 的关系

- `docs/` 是**过程记录**（一次性交接文档，已被 `.gitignore` 忽略、不进 git，且不会被 `flutter clean` 删）。
- `memory-bank/` 是**结论索引**（进 git、跨会话跨机器复用，每次任务自动维护）。
- 完整推导过程留在 HANDOFF / 日志里没问题，但**结论、复发判据必须回填到 memory-bank**，
  并在条目里注明「过程详见 docs/xxx.md」，这样下次不必再读长文。