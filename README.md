# i短剧 · 私人插件库

230 个插件安装包 · 216 条默认订阅 · 230 条全量订阅

## 当前状态（2026-12-04）

**站点已上线，订阅地址可用。**

| 地址 | 验证结果 |
| --- | --- |
| `https://sunjun0621.github.io/idj-plugins/` | HTTP 200 |
| `https://sunjun0621.github.io/idj-plugins/subscription.json` | HTTP 200 |
| `https://sunjun0621.github.io/idj-plugins/subscription-all.json` | HTTP 200 |

发布记录：仓库 `https://github.com/sunjun0621/idj-plugins` 为 Public，默认分支 `main`，GitHub Pages 已启用并构建完成，首次发布提交 `a54d525`。

线上校验结果：默认订阅 216 条、全量订阅 230 条、`packages/` 230 个安装包、订阅清单引用的安装包无缺失。

## 1. 文件说明

### 需要上传到 GitHub 的文件

| 文件或目录 | 作用 |
| --- | --- |
| `index.html` | 手机端插件库页面，插件搜索、筛选、详情和下载都在这里 |
| `subscription.json` | 默认订阅，216 条，已去掉官方源中同 ID 的 14 条重复项 |
| `subscription-all.json` | 全量订阅，230 条，包含官方源已有的同 ID 条目 |
| `catalog.json` | 站点页面使用的插件目录数据 |
| `packages/` | 230 个 `.idjplugin` 安装包，订阅清单里的下载地址都指向这里 |
| `robots.txt` | 禁止搜索引擎收录本站 |
| `.nojekyll` | 关闭 GitHub Pages 的 Jekyll 处理，保证所有静态文件按原样提供 |
| `README.md` | 本说明 |

### 只保留在本地、不要上传的文件

| 文件 | 原因 |
| --- | --- |
| `插件包_230个.zip` | 构建源包，站点运行不需要；上传只会增加仓库体积 |
| `_plugins_dump.tsv` | 构建用的插件元数据 |
| `官方订阅_live.json` | 官方订阅快照，构建时用来识别重复项 |
| `build_site.py` | 本地构建脚本 |
| `site_template.html` | 页面模板，`index.html` 由它生成 |
| `插件清单.xlsx` | 本地插件台账 |
| `发布包_GitHub上传用.zip` | 旧版 10 插件发布包，已过时 |
| `一键整理插件包.bat` | 旧版整理脚本，已过时 |
| `_*.py`、`_*.mjs`、`_*.png`、`_*.json`、`_*.txt` | 调试、截图和临时文件 |

注意：`index.html`、`subscription.json`、`subscription-all.json`、`catalog.json` 都是 `build_site.py` 自动生成的。不要直接手改这四份文件，下次构建会被覆盖。要改文案或数据，改 `site_template.html` 或 `_plugins_dump.tsv`，再重新运行构建。

GitHub Pages 的免费方案要求仓库是 Public，发布后任何人拿到链接都能直接访问页面和 230 个安装包。`robots.txt` 只是不让搜索引擎收录，不是访问密码。如果需要真正的私有访问，要换用带登录保护的静态托管（例如 Cloudflare Pages + Access）。

## 2. 发布到 GitHub Pages（已完成，留作重发参考）

本地预览（只用于看页面效果，不会让外网订阅地址变成可用）：

```powershell
cd "D:\Documents\DeepSeek Harness Workspace\workspace\1-project\iduanju-subscription"
python -m http.server 8080
```

然后浏览器打开 `http://localhost:8080/`。

### 2.1 网页操作

1. 登录 GitHub 账号 `sunjun0621`，新建一个 **Public** 仓库，名字必须是 `idj-plugins`，不要勾选初始化 README。
2. 进入仓库，点 **Add file → Upload files**。
3. 上传根目录这 7 项：`index.html`、`subscription.json`、`subscription-all.json`、`catalog.json`、`robots.txt`、`.nojekyll`、`README.md`。
4. 再把整个 `packages` 文件夹拖进去上传。230 个文件比较多，网页上传慢时改用下面的命令行方式。
5. 打开 **Settings → Pages**，Source 选 **Deploy from a branch**，Branch 选 `main`，目录选 `/ (root)`，点 **Save**。
6. 等 1 到 3 分钟，访问 `https://sunjun0621.github.io/idj-plugins/subscription.json`，能看到 JSON 就表示发布成功。

### 2.2 命令行发布（推荐）

在 PowerShell 中执行：

```powershell
cd "D:\Documents\DeepSeek Harness Workspace\workspace\1-project\iduanju-subscription"

git init -b main
git add index.html subscription.json subscription-all.json catalog.json robots.txt README.md .nojekyll packages
git commit -m "Publish i短剧 plugin library"

gh repo create sunjun0621/idj-plugins --public --source . --remote origin --push

gh api repos/sunjun0621/idj-plugins/pages -X POST `
  -f "source[branch]=main" -f "source[path]=/"
```

如果 `gh api` 提示 Pages 已经存在（HTTP 409），说明已经启用，跳过最后一条即可。

如果仓库已经创建过，不要重复执行 `gh repo create`，改用：

```powershell
git remote add origin https://github.com/sunjun0621/idj-plugins.git
git branch -M main
git push -u origin main
```

### 2.3 发布后验证

```powershell
# 应返回 200
(Invoke-WebRequest "https://sunjun0621.github.io/idj-plugins/subscription.json" -UseBasicParsing).StatusCode

# 默认版应为 216
(Invoke-RestMethod "https://sunjun0621.github.io/idj-plugins/subscription.json").plugins.Count

# 全量版应为 230
(Invoke-RestMethod "https://sunjun0621.github.io/idj-plugins/subscription-all.json").plugins.Count
```

本地也可以先验证：

```powershell
cd "D:\Documents\DeepSeek Harness Workspace\workspace\1-project\iduanju-subscription"
(Get-Content .\subscription.json -Raw | ConvertFrom-Json).plugins.Count
(Get-Content .\subscription-all.json -Raw | ConvertFrom-Json).plugins.Count
(Get-ChildItem .\packages\*.idjplugin).Count
```

期望结果分别是 `216`、`230`、`230`。

### 2.4 以后更新站点

```powershell
cd "D:\Documents\DeepSeek Harness Workspace\workspace\1-project\iduanju-subscription"
python build_site.py

git add index.html subscription.json subscription-all.json catalog.json packages
git commit -m "Update plugin library"
git push
```

GitHub Pages 会自动重新发布。订阅端如果还是旧列表，在 App 里刷新订阅，或者等几分钟后再试。

## 3. 在 App 里导入订阅

默认订阅地址：

```text
https://sunjun0621.github.io/idj-plugins/subscription.json
```

全量订阅地址：

```text
https://sunjun0621.github.io/idj-plugins/subscription-all.json
```

操作路径：

1. 打开 App。
2. 进入 **片源管理**。
3. 点 **订阅**。
4. 点 **添加订阅**。
5. 粘贴上面的默认订阅地址，保存。
6. 回到片源列表，刷新后就能看到 216 个插件。

### 默认版和全量版怎么选

- **默认版 `subscription.json`**：216 条，适合大多数人。官方源已经有的 14 个同 ID 插件不会重复显示，但安装包仍然保留在 `packages/` 里，需要时可以单独下载安装。
- **全量版 `subscription-all.json`**：230 条，适合没有添加官方订阅、想一次看全部插件的人。会和官方源出现同 ID 条目，二选一即可，不要两个都加。

订阅只是把插件目录加进 App，不会一次性安装 230 个插件。实际使用时点开某个插件再安装。

## 4. 18+ 插件

18+ 插件默认隐藏在隐藏片源里，需要手动解锁：

1. 进入 **片源管理**。
2. 找到 **隐藏片源** 或 **18+ 片源** 开关并解锁。
3. 返回插件列表刷新。

如果解锁后仍然看不到，先确认订阅已经刷新，再重启 App。默认版和全量版都包含 18+ 插件，区别只在是否包含官方源那 14 个重复项。

## 5. 以后新增插件

### 5.1 你只需要发一句话

把下面这段填好发给我即可，只有网址是必填：

```text
加插件：
网址：https://example.com
名称：站点名（不填就按网页标题）
类型：video / novel / comic / music（不填我来判断）
成人：是 / 否
```

收到后我会完成：访问站点、分析列表/分类/搜索/详情/播放接口、生成 `.idjplugin`、加入 `插件包_230个.zip`、补 `_plugins_dump.tsv`、重新构建站点、验证数量、发布到 GitHub。

### 5.2 手工添加的完整流程

如果自己要动手加，按下面顺序做，顺序错了会被构建脚本清掉：

1. 把新的 `.idjplugin` 放到 `插件包_230个.zip` 的**根目录**，不要放进子文件夹。文件名必须等于 `manifest.id + ".idjplugin"`。
2. 在 `_plugins_dump.tsv` 末尾追加一行，列的顺序是：`idx`、`fname`、`id`、`name`、`type`、`adult`、`description`。`idx` 接着当前最大编号往后排，`adult` 只能写 `True` 或 `False`。
3. 当前 `build_site.py` 和 `site_template.html` 里写死了 230、216、14 这些数字。增加插件时要同步改总数、默认订阅数和页面文案，否则页面显示的数量会对不上。
4. 运行 `python build_site.py`。它会清空并重建 `packages/`，只复制 `插件包_230个.zip` 里的包，所以第 1 步必须做。
5. 检查 `subscription.json`、`subscription-all.json`、`catalog.json` 的数量和 `packages/` 文件数是否一致。
6. 用第 2.4 节的命令提交并推送。

### 5.3 插件包结构

`.idjplugin` 是一个 JSON 文件，顶层两个字段：

```json
{
  "manifest": {
    "schema": 1,
    "id": "com.idj.ext.example",
    "name": "示例站点",
    "version": "1.0.0",
    "author": { "name": "作者名" },
    "description": "站点说明",
    "type": "video",
    "adult": false,
    "language": ["zh"],
    "minAppVersion": "1.5",
    "entry": "main.js",
    "permissions": {
      "http": ["example.com"],
      "media": ["*.example.com"],
      "cloudflare": false,
      "storage": true,
      "login": false
    },
    "capabilities": ["home", "category", "search", "detail", "play"],
    "integrity": "sha256-..."
  },
  "files": {
    "main.js": "export default { home, category, search, detail, play };"
  }
}
```

`main.js` 使用宿主的 `host.http.request`、`host.html.parse`、`host.error` 等 API，并按站点能力导出 `home`、`category`、`search`、`detail`、`play` 中的一部分或全部。实际生成时以能跑通目标站点为准，不要求每个插件都实现全部能力。

## 6. 常见问题

### 订阅地址为什么是 404

仓库还没创建或 Pages 还没启用。先完成第 2 节。若已经发布仍 404，检查仓库名是否正好是 `idj-plugins`、分支是否是 `main`、Pages 目录是否是 `/ (root)`。

### 为什么默认版只有 216 条，不是 230 条

230 个安装包里有 14 个和官方订阅源同 ID。默认版为了避免重复去掉了这 14 条；全量版保留全部 230 条。安装包本身都在 `packages/` 里，没有丢失。

### App 添加订阅失败

按顺序检查：

1. 浏览器直接打开订阅地址，确认返回 JSON 而不是 404。
2. 确认地址是 `https://` 开头，且没有多余空格。
3. 确认仓库是 Public，Private 仓库的 Pages 默认不可公开访问。
4. 刚发布时等 1 到 3 分钟，GitHub Pages 首次构建需要时间。
5. 还不行就删掉订阅重新添加，排除 App 缓存。

### 某个插件打不开或播放失败

通常是目标站点改版、换域名、加了 Cloudflare 验证或改了接口。把插件名和现象发我，我重新分析并更新对应 `.idjplugin`。单集失效和整站失效要分开看：单集失效多半是详情页规则变了，整站失效多半是域名或接口变了。

### 更新后 App 还是旧列表

GitHub Pages 和 App 都可能有缓存。先等几分钟，再在 App 里刷新订阅；仍有旧数据就删除订阅后重新添加。验证时以浏览器直接打开 `subscription.json` 看到的数量为准。

### 能不能只上传 `subscription.json`

不行。订阅清单里的 `manifest` 字段指向 `packages/xxx.idjplugin`，只上传清单会出现“能添加订阅但所有插件下载失败”。`packages/` 必须一起上传。

## 7. 当前版本

| 项目 | 数值 |
| --- | --- |
| 构建日期 | 2026-12-04 |
| 插件总数 | 230 |
| 默认订阅 | 216 |
| 官方源同 ID 重复项 | 14 |
| 全量订阅 | 230 |
| `packages/` 总大小 | 3,761,144 字节 |
