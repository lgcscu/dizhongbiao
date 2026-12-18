# dizhongbiao 插件源

本仓库用于存放桌面客户端**迪中标投标工具箱**的插件安装包与插件清单。客户端会读取本仓库的 `plugins.json` 与 `resources.json`，在「插件管理」「精选资源」中展示对应插件并提供下载。

- 主源：`https://raw.githubusercontent.com/lgcscu/dizhongbiao/main/`
- 备用源：`https://cdn.jsdelivr.net/gh/lgcscu/dizhongbiao@main/`

## 目录结构

```
plugins.json     插件清单（id、名称、版本、下载地址、sha256 等），供客户端「插件市场」自动下载安装
resources.json   资源清单（插件图标与精选资源详情：夸克网盘链接、提取码），供客户端「精选资源」展示
*.zip            各版本插件 ZIP 安装包（放在仓库根目录，文件名带版本号）
```

## 插件清单

| 插件 | 插件 ID | 当前版本 | 安装包 |
| --- | --- | --- | --- |
| 迪中标·Andy博士 | `dizhongbiao-pet` | 1.5.3 | `Dizhongbiao-pet-1.5.3-offline.zip` |
| 自定义主题插件 | `dizhongbiao-image-theme` | 1.2.1 | `Dizhongbiao-image-theme-1.2.1.zip` |

## 发布新版本

1. 将新的 ZIP 安装包上传到仓库根目录（文件名带版本号）。
2. 计算 `sha256sum <文件名>`，更新 `plugins.json` 中对应插件的 `version`、`releaseUrl`、`sha256`。
3. 如插件说明有变化，同步更新 `resources.json` 中对应条目的简介文字。
4. 客户端「刷新市场」后即可看到新版本。

## 许可说明

本仓库仅包含插件安装包及其清单文件；插件仅限在迪中标投标工具箱内安装使用，请勿用于其他用途或二次分发。
