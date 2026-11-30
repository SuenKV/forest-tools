# 森林工具包 · 在线更新仓库

本仓库是「森林工具包」（Office / Excel VSTO 插件系列）的**在线更新源**，不包含源码。

## 目录结构

```
update/
├── manifest.json            ← 更新清单（客户端每次检查更新时拉取）
└── 森林工具包_<版本>.exe      ← CardSetup 打包的单文件安装包（安装器 + 内置载荷）
```

## 更新流程

1. 客户端（插件 / 森林助手）下载 `update/manifest.json`
2. 比对 `version` 与本机版本，有新版则提示
3. 按 `files[].urls.gitee` 下载安装包（SHA-256 校验 + RSA 验签通过后安装）
4. 检测到 Office 全部关闭后静默安装，完成后自动重开

## 清单字段说明

| 字段 | 说明 |
|---|---|
| `version` / `tag` | 最新版本号 / 标签 |
| `notes` | 本期更新说明 |
| `files[]` | 安装包：文件名、SHA-256、字节数、下载直链 |
| `history[]` | 往期版本摘要（供客户端「更新日志」展示） |
| `signature` | RSA-SHA256 签名（覆盖 version+tag+文件指纹，防篡改） |

## 相关仓库

- GitHub 镜像：https://github.com/SuenKV/forest-tools
- 作者公众号：你好森林（反馈与使用说明）
