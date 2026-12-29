# 历史用过的网站整理（本会话轨迹核验）

> 范围说明：以下只整理**本次会话轨迹中出现过、且有工具访问/下载/登录操作，或你本人贴出链接/命令**的网站；我无法读取你设备浏览器里的完整历史记录。
> 核验来源：本会话 `trajectory.jsonl`、你贴出的终端输出与消息；线上站点 `https://zhaozichengmc.github.io/`。
> 分类：**已操作/已登录** > **贴过链接或命令** > **检索中出现、未确认使用**。

## 一、已操作 / 已登录 / 已下载核验

### 1. GitHub 生态
| 域名 | 用途 | 核验状态 |
|---|---|---|
| github.com | GitHub 登录、密码重置、个人仓库 `zhaozichengmc.github.io`、浏览他人仓库与搜索 | 已浏览器操作 |
| api.github.com | 查询仓库信息、搜索仓库、查 Pages 构建状态 | 已通过 API 调用 |
| docs.github.com | GitHub Pages 官方文档（About Pages、Pages limits） | 已抓取 |
| raw.githubusercontent.com | 读取 termux/proot-distro 的 Ubuntu aarch64 配置 | 已抓取 |
| githubstatus.com | GitHub 状态页 | 已抓取 |
| zhaozichengmc.github.io | 你自己的 GitHub Pages 个人主页 | 已上线，HTTP 200 |
| web.archive.org | 查阅 GitHub New 页面存档 | 已抓取 |

### 2. 钛盘 / TMPLINK（网盘与千星计划）
| 域名 | 用途 | 核验状态 |
|---|---|---|
| tttttt.link | 钛盘官网、登录后台、文件页、CLI 授权页、加速/直链/MCP 设置页 | 已浏览器操作 + 命令调用 |
| ca-v2.cntmp.link | 图吧工具箱 RAR 文件下载直链 | 命令下载 |
| public.5t-cdn.com | 安装脚本、CLI 二进制、SHA-256 校验和、Windows 客户端、Docker 镜像清单/标签 | 命令抓取与下载核验 |
| tmp-api.vx-cdn.com | 直链 API / Streamable HTTP MCP 端点 | 命令调用 |
| tmp-cli.vx-cdn.com | CLI 下载页 | 已抓取 |
| tfile.app | Docker 镜像使用页面 | 已抓取 |
| mesh.5t-cdn.com | 钛盘前端 JS 中的 API 域名（材料解析出现） | 解析到前端资源，未直接打开页面 |

### 3. 邮箱与云服务 API
| 域名 | 用途 | 核验状态 |
|---|---|---|
| outlook.live.com | 微软邮箱收件（收到 SourceForge 下载邮件） | 你贴出邮件链接 |
| console.volcengine.com | 火山方舟 API Key 控制台链接 | 你贴出链接 |
| ark.volcengine.com | 方舟控制台/文档域名 | 对话材料出现 |
| docs.volcengine.com | 方舟 API Key 管理文档 | 检索材料出现 |
| ark.cn-beijing.volces.com | 方舟 OpenAPI 基址（配置说明用） | 对话材料出现 |
| volcengine.cn | 火山引擎文档域名 | 检索材料出现 |

### 4. 硬件检测工具与下载站
| 域名 | 用途 | 核验状态 |
|---|---|---|
| crystalmark.info | CrystalDiskInfo 官网（下载页、产品跳转） | 已浏览器操作 + 抓取 |
| sourceforge.net | CrystalDiskInfo 9.9.6 项目文件页、邮件下载链接 | 已浏览器操作 + 抓取 |
| downloads.sourceforge.net | CrystalDiskInfo exe/zip 下载直链 | 命令下载 |
| master.dl.sourceforge.net | SourceForge 镜像下载直链（带 fid/签名参数） | 命令下载与哈希核验 |
| 7-zip.org | 7-Zip Linux arm/arm64/x86/x64 压缩包链接 | 你贴出链接 |
| tbtool.cn | 图吧工具箱官网及下载页 | 已抓取 |
| tualatin.club | 图吧工具箱相关站点 | 命令访问 |
| apac.tualatin.club | 图吧工具箱 exe 直链 | 命令下载 |
| gzi-download.weiyun.com | 微云存储的图吧工具箱 exe 直链 | 命令下载 |

### 5. Minecraft 相关
| 域名 | 用途 | 核验状态 |
|---|---|---|
| mcmod.cn | 整合包页面 `modpack/1159.html` | 已抓取 |
| modrinth.com | 检索模组（AI Gaze） | 已抓取 |
| curseforge.com | 检索模组（AI Gaze） | 已抓取 |
| api.github.com 内仓库 | HMCL、PCL2-CE、PrismLauncher 等启动器仓库信息查询 | 已 API 调用 |
| patch.ali213.net | 游侠补丁页 | 已抓取 |

### 6. 系统、Termux / Ubuntu 镜像与包源
| 域名 | 用途 | 核验状态 |
|---|---|---|
| ports.ubuntu.com | proot Ubuntu apt 源（noble） | 你终端输出 |
| archive.ubuntu.com | Ubuntu 软件包（boost、innoextract） | 命令抓取 |
| cdimage.ubuntu.com | ubuntu-base arm64 rootfs 镜像（24.04.3 / 24.04.5 等） | 命令抓取 |
| mirrors.ustc.edu.cn | Termux 主源镜像 Packages | 命令抓取 |
| mirrors.aliyun.com | Ubuntu / Termux 镜像 | 命令与终端输出 |
| mirror.sysu.edu.cn | Ubuntu / Kali 镜像中的 innoextract 包 | 命令抓取 |
| ftp.debian.org | Debian innoextract deb 包 | 命令抓取 |
| ftp.riken.go.jp | Ubuntu 镜像 | 检索材料出现 |
| 多个教育网 Termux 镜像 | iscas、sau、sdu、cernet、cqupt、sustech 等 | 你 `pkg update` 输出中列出 |

### 7. 视频与社区
| 域名 | 用途 | 核验状态 |
|---|---|---|
| iesdouyin.com | 抖音分享视频页面（3 条分享链接） | 已抓取 |
| douyin.com | 抖音视频页 | 已抓取/命令访问 |
| v26-web.douyinvod.com | 抖音视频 MP4 CDN 直链 | 命令下载 |
| m.bilibili.com | B 站视频 `BV14zjx68Emt` | 已抓取 |

### 8. 本机 / 本地服务地址（不是公网网站）
| 地址 | 用途 | 核验状态 |
|---|---|---|
| 127.0.0.1:11434 | 本地 Ollama 服务接口 | 对话材料出现 |
| 127.0.0.1:8000 / :1234 / :3080 / :8081；localhost:8080 / :8081 | 本地 API、代理或 Maven 仓库端口 | 对话材料出现 |
| 127.0.0.1:8118 | 本地代理端口提及 | 对话材料出现 |
| httpbin.org | POST 请求测试 | 命令材料出现 |

## 二、你贴过链接或提到的网盘 / 搜索入口
| 域名 | 用途 | 备注 |
|---|---|---|
| pan.baidu.com | 百度网盘分享链接 | 你提到下载被限速约 80 KB/s |
| pan.quark.cn | 夸克网盘分享链接 | 贴出链接材料 |
| pan.xunlei.com | 迅雷网盘分享链接 | 贴出链接材料 |
| pan.guangyapan.com | 广网盘分享链接 | 贴出链接材料 |
| bing.com | 必应搜索 / ping 对比 | 你对比过必应与百度延迟 |
| baidu.com | 百度搜索 / ping 对比 | 你对比过必应与百度延迟 |
| tmp.link | 钛盘旧域名/国内加速版称呼 | 实际核验到的后台与下载域名是 `ttttt.link`；`tmp.link` 与当前后台入口的对应关系未实测 |

## 三、检索中出现、未确认你本人使用
以下域名只在搜索结果、文章或第三方页面里出现，本轮没有浏览器登录、下载或 API 操作，**不能算作你已使用**：

- 联想/惠普支持类：`support.lenovo.com`、`pcsupport.lenovo.com`、`psref.lenovo.com`、`newsupport.lenovo.com.cn`（已抓取首页）、`support.hp.com`、`item.lenovo.com.cn`、`iknow.lenovo.com.cn` 等。
- 启动器/MC 社区：`hmcl.huangyuhui.net`、`prismlauncher.org`、`minebbs.com`、`fabricmc.net`、`minecraft.net`、`feathermc.com`、`betacraft.uk`、`mgcraft.net`、`mcmod.cn` 子站等。
- 第三方软件下载站：`hybase.com`、`xitongzhijia.net`、`m.onlinedown.net`、`downkuai.com`、`jb51.net`、`appinn.com`、`landiannews.com`、`ghxi.com`、`hwinfo.com`、`aida64.com`、`techpowerup.com`、`wingetly.io` 等。
- AI / DeepSeek 本地部署文章：`deepseek.csdn.net`、`dev.to`、`docs.vllm.ai`、`parallel.ai`、`homelabpicks.com`、`opscanopy.com` 等大量博客。
- 资讯/论坛：`v2ex.com`、`git-stars.org`、`libhunt.com`、`nga.178.com`、`bbs.kafan.cn`、`chiphell.com`、`blog.csdn.net`、`juejin.cn`、`segmentfault.com`、`sohu.com`、`36kr.com` 等。
- 电商/比价：`1688.com`、`item.jd.com`、`walmart.com`、`newegg.com`、`seagate.com`、`icecat.biz` 等。
- 网盘/临时文件分享项目：`send.keven.fyi`、`ghostdrop.gimeno.dev`、`diamonddigital.dev`、`zerofs.link`、`123pan.com` 等，多为 GitHub 自部署项目检索结果。

## 四、不确定项
1. `tmp.link` 是否就是当前 `ttttt.link` 的同一后台域名，未实测。
2. 联想、惠普等支持站点的具体子站，除 `newsupport.lenovo.com.cn` 外，本轮没有实际打开记录。
3. 你手机/电脑浏览器的历史记录、收藏夹和下载历史，不在本会话可读范围内，本清单无法覆盖。

---
**信心分：8/10**（公网域名与操作记录来自轨迹核验；“是否本人日常使用”只能依据本会话证据判断，未覆盖设备本地历史）。
