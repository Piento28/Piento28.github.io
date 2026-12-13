# 个人学术主页维护指南

本仓库使用 al-folio、Jekyll 4 和 GitHub Pages。用中文与用户沟通，保持网站原有语言、风格和架构。以实际配置、模板和工作流为准，区分主题示例和本人资料。当前构建会将本文件复制到发布目录，勿写入密钥、私有路径或未公开资料。

## 每次维护

1. 先读 [.github/copilot-instructions.md](.github/copilot-instructions.md)，运行 `git status -sb`、`git branch -vv`、`git remote -v`。检查用户已有改动和暂存区，保护未跟踪文件。
2. 核对远程地址后运行 `git fetch origin`，用 `git rev-list --left-right --count HEAD...origin/main` 查看本地独有和远程独有的提交数。必要时查看 `git log --oneline HEAD..origin/main`。若无法获取，说明限制，可用 `git ls-remote origin HEAD refs/heads/main refs/heads/gh-pages` 只读核对。不要把缓存当作实时状态。
3. 如有远程更新、分叉或工作区冲突，先判断影响并说明同步方案。不要自动拉取合并、变基、清理、覆盖、丢弃改动或强推。避免对无关文件做格式化和换行符转换。
4. 只做用户要求的最小改动。姓名、联系方式、经历、作者顺序、论文、引用与课程信息以用户确认的资料为准，不能从示例推断。缺少事实时先询问。不要顺手清空模板、升级依赖或更换主题。
5. 完成后检查 `git diff --check`、`git diff`、`git diff --cached` 和 `git status -sb`。汇报改动、测试结果、未验证项和风险。**commit 和 push 均需事先得到用户明确同意**，只同意提交不代表同意推送。按文件暂存，遵循 [.github/GIT_WORKFLOW.md](.github/GIT_WORKFLOW.md)。未经授权不触发会写回仓库或发布的工作流。

## 内容与渲染

| 需求       | 维护入口与核对项                                                                                                                                                                                                                                                                 |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 全站与导航 | `_config.yml` 管姓名、域名、集合、插件和功能开关。页面头部的 `permalink`、`nav`、`nav_order` 与 `_includes/header.liquid` 控制路由和导航。隐藏导航不等于取消发布。                                                                                                               |
| 首页与联系 | `_pages/about.md` → `_layouts/about.liquid`。照片在 `assets/img/`，联系方式在 `_data/socials.yml`。首页可显示公告、近期文章和精选论文。`about_einstein.md` 已排除。                                                                                                              |
| 论文       | 编辑 `_bibliography/papers.bib`，保持引用键唯一。jekyll-scholar 按年份倒序分组，`_pages/publications.md` 提供搜索，`_layouts/bib.liquid` 生成条目。`selected={true}` 用于首页。核对 `_config.yml` 的 scholar 姓名匹配、`_data/coauthors.yml`、`_data/venues.yml`、PDF 与预览图。 |
| 教学       | `_pages/teaching.md` 设置日历和时区。`_teachings/*.md` 使用 course 布局，维护 year、term、instructor、course_id、schedule 等。`_includes/courses.liquid` 按年份倒序分组、组内按 term 排序。核对详情、课表和资料链接。                                                            |
| 简历       | `_pages/cv.md` 选用 RenderCV，`_layouts/cv.liquid` 读取 `_data/cv.yml` 中的 cv。下载链接由 cv_pdf 单独指定，核对它与生成文件是否一致。                                                                                                                                           |
| 其他内容   | `_news/` 公告、`_posts/` 博客、`_projects/` 项目、`_books/` 书评、`_pages/profiles.md` 成员、`_data/repositories.yml` 仓库展示。                                                                                                                                                 |
| 样式与交互 | `_layouts/` 管页面结构，`_includes/` 管复用组件，`_sass/` 管样式，`_scripts/` 和 `assets/js/` 管脚本，`_plugins/` 扩展构建。不要直接编辑生成目录 `_site/` 或发布分支。                                                                                                           |

按文件类型查阅 [.github/instructions/](.github/instructions/) 中的 Markdown、YAML、BibTeX、Liquid 和 JavaScript 说明。定制与排障参见 [CUSTOMIZE.md](CUSTOMIZE.md)、[INSTALL.md](INSTALL.md) 和 [TROUBLESHOOTING.md](TROUBLESHOOTING.md)。

## Windows 本地预览与验证

推荐 WSL 2 后端的 Docker Desktop，使用 Linux 容器。在仓库根目录用 PowerShell 执行以下命令。先检查 `git status --short -- Gemfile.lock`，若有改动先保护文件并暂停启动。仓库的 `bin/entry_point.sh` 会还原已跟踪的锁文件，重载配置时也会执行。

```powershell
docker version
docker compose version
docker compose config --quiet
docker compose pull
docker compose up
```

- 按当前 `baseurl` 打开 [本地预览](http://localhost:8080/)。Compose 挂载当前目录，Jekyll 轮询文件变化，LiveReload 使用 35729 端口。配置变更未生效时执行 `docker compose restart jekyll`。结束用 Ctrl+C 和 `docker compose down`。
- 自定义域名由 `CNAME` 与 `_config.yml` 的 url、baseurl 共同决定。若确认根路径部署，baseurl 应为空，本地相应访问 http://localhost:8080/ 。检查硬编码的 /al-folio/、生成链接和实际资源位置。未经授权不要更改线上路径。
- 每次改动尽量预览受影响页面。提交前遵守原项目检查要求，首次缺依赖时用 `npm install --save-dev prettier @shopify/prettier-plugin-liquid`，在干净的隔离副本运行 `npx prettier . --write`，核对差异，仅带回任务范围内的格式修改。用 `docker compose up --build` 重建并检查导航、图片、移动布局、明暗模式与相关功能。无法验证时明确告知用户。

## 自动化与部署

- [引用更新](.github/workflows/update-citations.yml) 计划每周一、三、五 UTC 00:00（北京时间 08:00）或手动运行。Python 3.13 安装 requirements.txt，`bin/update_scholar_citations.py` 用 scholarly 读取 socials.yml 的 scholar_userid 对应的公开记录，重建 `_data/citations.yml`，有差异时自动提交推送。该脚本不会维护 papers.bib，不要用它试跑覆盖真实缓存。
- 徽章依赖 BibTeX 的 google_scholar_id 和缓存。链接使用 site.data.socials.scholar_userid，精确查找使用 site.scholar_userid，另有论文 ID 子串回退。排错时核对完整的作者 ID 与论文 ID、缓存日期和页面显示。工作流对脚本限时 90 秒，失败后仍可继续，需查看步骤摘要和实际文件变化。
- [部署](.github/workflows/deploy.yml) 在 main/master 匹配路径的推送、PR 或手动触发时构建。Ruby 3.3.x、Python 3.13、ImageMagick 和 nbconvert 支持生产构建，执行 `JEKYLL_ENV=production bundle exec jekyll build` 后由 PurgeCSS 清理样式。PR 只构建，其他事件将 `_site` 发布到 gh-pages。检查 Pages 来源、发布提交对应的源码、域名和实际页面。AGENTS.md 也匹配部署路径。
- 引用工作流的 PAT 配置已注释。自动写回后不要假定已重新部署，分别核对 main、Actions 和 gh-pages。另有 [RenderCV](.github/workflows/render-cv.yml) 生成并回写简历产物，以及格式、链接、可访问性、CodeQL、Lighthouse、目录和 Docker 相关工作流。排障先看具体触发条件、权限与日志。
