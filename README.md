# Omni PDF

<img src="web/icons/pwa-192.png" width="88" height="88" alt="Omni PDF" align="right" />

[![许可](https://img.shields.io/badge/%E8%AE%B8%E5%8F%AF-MIT-a5b4fc?style=flat-square)](LICENSE)[![Vue](https://img.shields.io/badge/Vue-3-42b883?style=flat-square&logo=vuedotjs&logoColor=white)](https://vuejs.org)[![TypeScript](https://img.shields.io/badge/TypeScript-6-3178c6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)[![Node](https://img.shields.io/badge/Node.js-22-5fa04e?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org)

站点 [omni.guohv.com](https://omni.guohv.com/)，眼下是一页占位，等第一个能用的版本再换。

在浏览器界面里处理 PDF，文件留在本机。

打开就能读、能批注、能拆能拼；要改字的地方单独改一个字不改整段版式；要保护的地方加口令、加签名、把敏感信息涂黑。部署可以是一台内网机器上的容器，也可以是一个双击就能开的桌面程序。

## 能做什么

**阅读与批注**

- 高保真渲染，文本层可选中、可复制
- 高亮、下划线、批注、便签、图形标记，批注可导出可汇总

**页面结构**

- 拆分、合并、插入、删除、旋转、重排、裁剪、提取页面
- 页面编号、水印、页眉页脚、书签与目录

**内容编辑**

- 文本替换：单行内换字不错位，字体可换、缺字可补
- 图片与矢量对象替换、移动、缩放
- 表格与表单字段的填写与扁平化

**格式转换**

- 图片与 PDF 互转，扫描件补文本层
- Office、Markdown、HTML 转 PDF（调用本机已有转换器，不内置庞大运行时）
- PDF/A 输出与基础预检

**整理与优化**

- 压缩、去空白页、统一页面尺寸、去除隐藏信息
- 批量重命名、批量加水印、批量导出

**保护与合规**

- 口令与权限、密文（按识别结果批量涂黑）、证书签名与时间戳
- 元数据清理、修订记录清除

**识别与判定**

- OCR 与版面还原，表单与票据字段抽取
- 敏感信息定位后交给对应工具处理，判定与执行分开

**批量与接口**

- 同一套能力两种入口：编辑器面向当前文档，工具页面向一批文件
- 对外只有一套接口，脚本和流水线直接调用

## 形态

- 浏览器界面 + 本机服务，一条命令起容器，数据目录挂载在宿主机
- 桌面打包可选，面向只有一台电脑、不想装容器的场景
- 不做在线 SaaS：不做账号，不做云端存储，不要求上传

## 技术栈

- 界面：Vue 3 + TypeScript + Element Plus
- 服务：Node.js 负责任务编排、文件会话与批处理队列
- PDF 内核：渲染与文本层走 PDF.js，结构操作走 pdf-lib 与 qpdf，加密与签名走成熟库；重计算的解析与内容流处理留给可选的原生内核
- 许可红线：核心不引入 AGPL 组件，能力更强的 AGPL 库只以可选模块形式接入

## 目录结构（规划）

```
omni-pdf/
├── apps/
│   ├── web/              # Vue 3 + TypeScript 界面
│   └── server/           # Node.js 服务与任务队列
├── packages/
│   ├── core/             # 文档会话与能力编排
│   ├── pdf-io/           # 解析、渲染、保存
│   ├── tools/            # 各能力域的实现
│   └── shared/           # 类型、常量、错误码
├── docs/
└── scripts/
```

## 边界

- 不承诺段落重排到换行重算：改字保证不错位，版式大改交给专门的排版软件
- 不做图像创作，不做 Office 排版替代品
- 不做账号体系与云同步

## 站点占位

`web/index.html` 是单独一页，跟将来的应用壳不共用代码，交给 Cloudflare Worker 的 assets 直接对外，绑 `omni.guohv.com`。

```powershell
npm install
npm run dev      # 本地起在 8787
npm run deploy   # 发布
```

配置全在根目录 `wrangler.jsonc`：Worker 名 `omni-pdf`，资源目录 `./web`，`routes` 里写着 `omni.guohv.com` 并开了 `custom_domain`。换域名只改这一处，改完重新发布，解析记录由 Worker 自己建；域名不在同一个 Cloudflare 账号下会失败。

## 发布上线

推 `main` 就是上线，`.github/workflows/deploy.yml` 里只有一步 `npx --yes wrangler@4 deploy`，没有构建（这页是手写的静态文件）。手动发一次、或者想知道线上是哪一版，用 `npm run deploy`，控制台的 Workers & Pages 里也能看到版本列表和回滚入口。

**Cloudflare 侧**

令牌在控制台右上角头像 → API 凭据 → API 令牌 → 创建自定义令牌，权限三组：

| 权限 | 范围 | 少了会怎样 |
| --- | --- | --- |
| Workers Scripts → 编辑 | 账户 | 传不上去，第一步就 403 |
| Workers Routes → 编辑 | 区域 `guohv.com` | 绑不上 `omni.guohv.com` |
| Account Settings → 读取 | 账户 | 不带账号 ID 跑时会卡住 |

建完那串值只显示一次，先复制走。

**GitHub 侧**

仓库 → Settings → Secrets and variables → Actions → New repository secret，两条：

- `CLOUDFLARE_API_TOKEN`：上一步的令牌值
- `CLOUDFLARE_ACCOUNT_ID`：账号 ID，控制台首页右栏或 `npx wrangler whoami` 都能看到

密钥按仓库各存一份，不跨仓库共享。`main` 上什么都没配的时候，`deploy` 这一步会直接失败，不会悄悄什么都不发。


## 协议

代码 MIT。