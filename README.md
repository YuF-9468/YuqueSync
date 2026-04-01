# YuqueSync - 语雀文档同步容器

## 新版 Cookie 认证支持

### 认证方式（推荐）

**方式一：完整 Cookie 字符串（推荐）**

新版语雀可能移除了 `_yuque_session` 字段，建议使用完整 Cookie：

```bash
YUQUE_COOKIE="receive-cookie-deprecation=1; lang=zh-cn; yuque_ctoken=VCVCNRh6Gg7kSVFyUmNKzffn; acw_tc=xxx; ssxmod_itna=xxx; ssxmod_itna2=xxx"
```

**方式二：分开的 Token 和 Session（兼容旧版）**

```bash
YUQUE_TOKEN="xxx"
YUQUE_SESSION="yyy"
```

### 获取 Cookie

1. 打开浏览器登录语雀
2. 按 F12 打开开发者工具
3. 切换到 Network 标签
4. 刷新页面，找到任意一个请求
5. 在请求头中找到 Cookie
6. 复制完整的 Cookie 字符串

### 环境变量配置

```bash
# 必需：完整 Cookie（推荐）
YUQUE_COOKIE="your-cookie-string"

# 可选：语雀基础 URL（企业私有部署时需要）
YUQUE_BASE_URL=https://your-company.yuque.com

# 可选：导出格式（pdf 或 markdown）
EXPORT_FORMAT=pdf

# 可选：保存路径
SAVE_PATH=./downloads

# 可选：同步间隔（分钟）
MONITOR_INTERVAL_MINUTES=10
```

### Docker 运行

```bash
docker run -d \
  --name yuque-sync \
  --restart always \
  -e YUQUE_COOKIE="your-cookie-string" \
  -v /path/to/save:/data \
  ghcr.io/deadmau5v/yuquesync:latest
```

## 功能特性

- 🔄 实时同步更新
- 📄 支持 PDF 和 Markdown 两种导出格式
- 🗂️ 支持同步整个知识库
- 🔍 智能检测文档变更
- 📖 PDF 导出包含目录（TOC）支持
- 📝 保持原文档格式
- 🔄 保留元数据
- 🖥️ 跨平台支持 Windows、Mac 和 Linux
- 📦 开箱即用，无需复杂配置
- 🎨 支持浅色/深色主题
- 💾 文档备份功能
- 🐳 Docker 容器化部署
