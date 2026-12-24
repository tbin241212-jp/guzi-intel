---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: c4cf459de1c86ea89b7c360684f050fe_c5ca66deffc611f19b6352540072b1e8
    ReservedCode1: t8GNpEynkLMN1DnH0xTij7ZvXTFvA7ypdQXLWnpjR27hKu1n0UII9th0lKguv88qYRw6mb3J5SFJvfeBSl3S2r1fsz239BTBhFkPKUbC7Y/oPZFEAKl5VtDhdfFFODgdKavdA7ZKfPSdenilqrgE443eQ0qXdg0m/lOherN7mqCQQGSlcHRb0UPDtys=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: c4cf459de1c86ea89b7c360684f050fe_c5ca66deffc611f19b6352540072b1e8
    ReservedCode2: t8GNpEynkLMN1DnH0xTij7ZvXTFvA7ypdQXLWnpjR27hKu1n0UII9th0lKguv88qYRw6mb3J5SFJvfeBSl3S2r1fsz239BTBhFkPKUbC7Y/oPZFEAKl5VtDhdfFFODgdKavdA7ZKfPSdenilqrgE443eQ0qXdg0m/lOherN7mqCQQGSlcHRb0UPDtys=
---

# 周边情报站 · 静态版

官方厂家侧周边商品情报，纯静态网页，不需要服务器、不需要数据库。
整个文件夹直接放到 GitHub Pages 上就能访问。

---

## 一、这个文件夹里有什么

```
buyer_intel_static/
├── index.html          页面本体（HTML + CSS + JS 全部内联，单文件）
├── favicon.ico         站点图标
├── data/
│   └── items.json      全部 558 条商品数据（188 KB）
└── assets/
    └── images/         1116 张图（558 张缩略图 + 558 张大图，共约 32 MB）
```

- 数据文件里每条商品含：编号、名称、IP、品类、渠道、来源类型、价格、货币、
  状态、开售时间、官方商品页链接、商品编号。
- 图片命名规则：`{商品编号}.thumb.jpg`（列表用）与 `{商品编号}.full.jpg`（详情用）。
- 页面打开时一次性读取 `items.json`，之后筛选、搜索、排序、分页全部在浏览器本地完成，
  不再请求服务器，所以速度很快、也不会因为后台挂了而打不开。

---

## 二、部署到 GitHub Pages（注册完账号后照做）

### 关键提醒：不要用网页拖拽上传

GitHub 网页版一次最多上传 100 个文件，这里共有 1116 张图，拖拽要传十几次，很容易出错。
**请用 GitHub Desktop 客户端上传**，它可以直接把整个文件夹拖进去。

### 步骤

1. **下载 GitHub Desktop**（一次性，之后不用管）
   https://desktop.github.com/

2. **登录并新建仓库**
   打开 GitHub Desktop → `File` → `New repository`
   - Name：`buyer-intel`（或任意名字，会成为网址的一部分）
   - Local path：随便选一个本地位置
   - 勾选 `Initialize this repository with a README`
   - 点 `Create repository`

3. **把静态包放进去**
   打开上一步创建的本地文件夹，把 `buyer_intel_static` 里的
   **所有内容**（`index.html`、`favicon.ico`、`data`、`assets`）全部复制进去，
   覆盖原有的 README（本文件也可以一起放进去）。

4. **提交并发布**
   回到 GitHub Desktop：
   - 左下角填一句说明，比如 `首次上传静态版`
   - 点 `Commit to main`
   - 点顶部 `Publish repository`
   - **取消勾选 `Keep this code private`**（Pages 免费版需要公开仓库）

5. **开启 Pages**
   浏览器打开 `https://github.com/你的用户名/buyer-intel`
   → `Settings` → 左侧 `Pages`
   → `Source` 选 `Deploy from a branch`
   → `Branch` 选 `main`，目录选 `/ (root)`
   → `Save`

6. **等 1~3 分钟**，访问：

   ```
   https://你的用户名.github.io/buyer-intel/
   ```

   这个网址可以直接发给别人（比如发给女儿），手机电脑都能打开。

### 如果打不开

| 现象 | 原因与处理 |
|---|---|
| 404 | Pages 还在构建，等 3 分钟后强制刷新；或检查 Branch 是否选成 main / root |
| 页面空白、提示"数据载入失败" | 说明 `data/items.json` 没传上去，检查仓库根目录下是否有 data 文件夹 |
| 商品卡片是空白灰块 | 图片没传全，检查 `assets/images/` 下是否有 1116 个文件 |
| 样式全乱 | `index.html` 不在仓库根目录，把它移到最外层 |

---

## 三、本地预览（想先在电脑上看效果）

浏览器有安全限制，**直接双击 index.html 是打不开的**（读不到 json 文件），
必须用本地服务器。在文件夹里空白处按住 Shift + 右键 →「在此处打开 PowerShell」，
执行：

```powershell
python -m http.server 8899
```

然后浏览器访问 `http://127.0.0.1:8899/`。看完在窗口按 `Ctrl+C` 停止。

---

## 四、以后怎么更新数据

数据变了以后，只需要替换两个地方，再提交一次：

1. `data/items.json` —— 重新导出（558 条 → 新条数）
2. `assets/images/` —— 新增商品的图片按 `{编号}.thumb.jpg` / `{编号}.full.jpg` 命名放进去

在 GitHub Desktop 里会看到变更，填说明 → `Commit to main` → `Push origin`，
等 1 分钟线上就更新了。旧图不用删。

---

## 五、已知情况

- 数据共 558 条，全部为官方渠道商品，同人侧 0 条（页面已预留「同人」筛选入口）。
- 覆盖 14 个 IP、5 个官方渠道、15 个品类。
- 天猫库洛店、明日方舟店为采样数据（翻页被平台拦截），商品数少于店铺真实总数；
  京东今州专卖店同样被登录墙拦截。
- 鹰角官方店以美元计价，页面按 USD 显示 `$`，其余按 CNY 显示 `¥`。
- 图片已压缩：缩略图 220×220、大图 640×640，总体积从 53 MB 降到 32 MB，
  手机流量下也能接受。
- 价格为采集时点快照，会随官方调价、下架变化，页面底部已注明以官方为准。

---

生成时间：2026-12-25
*（内容由AI生成，仅供参考）*
