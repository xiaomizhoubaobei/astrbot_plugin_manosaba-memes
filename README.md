# 魔裁 Memes - AstrBot 插件

[![GitHub Repo stars](https://img.shields.io/github/stars/xiaomizhoubaobei/astrbot_plugin_manosaba-memes)](https://github.com/xiaomizhoubaobei/astrbot_plugin_manosaba-memes/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/xiaomizhoubaobei/astrbot_plugin_manosaba-memes)](https://github.com/xiaomizhoubaobei/astrbot_plugin_manosaba-memes/forks)
[![GitHub watchers](https://img.shields.io/github/watchers/xiaomizhoubaobei/astrbot_plugin_manosaba-memes)](https://github.com/xiaomizhoubaobei/astrbot_plugin_manosaba-memes/watchers)
[![GitHub issues](https://img.shields.io/github/issues/xiaomizhoubaobei/astrbot_plugin_manosaba-memes)](https://github.com/xiaomizhoubaobei/astrbot_plugin_manosaba-memes/issues)
[![GitHub license](https://img.shields.io/github/license/xiaomizhoubaobei/astrbot_plugin_manosaba-memes)](https://github.com/xiaomizhoubaobei/astrbot_plugin_manosaba-memes/blob/main/LICENSE)
[![GitHub release (latest by date)](https://img.shields.io/github/v/release/xiaomizhoubaobei/astrbot_plugin_manosaba-memes)](https://github.com/xiaomizhoubaobei/astrbot_plugin_manosaba-memes/releases)
[![Commit Activity](https://img.shields.io/github/commit-activity/w/xiaomizhoubaobei/astrbot_plugin_manosaba-memes)](https://github.com/xiaomizhoubaobei/astrbot_plugin_manosaba-memes/commits/main)
[![GitHub last commit](https://img.shields.io/github/last-commit/xiaomizhoubaobei/astrbot_plugin_manosaba-memes)](https://github.com/xiaomizhoubaobei/astrbot_plugin_manosaba-memes/commits/main)
[![GitHub contributors](https://img.shields.io/github/contributors/xiaomizhoubaobei/astrbot_plugin_manosaba-memes)](https://github.com/xiaomizhoubaobei/astrbot_plugin_manosaba-memes/graphs/contributors)
![Python Version](https://img.shields.io/badge/Python-3.12+-blue.svg)
![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)
![Status](https://img.shields.io/badge/status-active-success.svg)
[![Language](https://commit.cool/badge/language/XMZZUZHI/Astrbot/astrbot_plugin_manosaba-memes)](https://github.com/xiaomizhoubaobei/astrbot_plugin_manosaba-memes)
[![Repo Size](https://img.shields.io/github/repo-size/xiaomizhoubaobei/astrbot_plugin_manosaba-memes.svg)](https://github.com/xiaomizhoubaobei/astrbot_plugin_manosaba-memes)
[![Repo Age](https://commit.cool/badge/age/XMZZUZHI/Astrbot/astrbot_plugin_manosaba-memes)](https://cnb.cool/XMZZUZHI/Astrbot/astrbot_plugin_manosaba-memes)
[![Issue Close Rate](https://commit.cool/badge/issues/close_rate/XMZZUZHI/Astrbot/astrbot_plugin_manosaba-memes)](https://cnb.cool/XMZZUZHI/Astrbot/astrbot_plugin_manosaba-memes)
[![PR Merge Rate](https://commit.cool/badge/pull/merge_rate/XMZZUZHI/Astrbot/astrbot_plugin_manosaba-memes)](https://cnb.cool/XMZZUZHI/Astrbot/astrbot_plugin_manosaba-memes)

用 AstrBot 生成《魔法少女的魔女审判》表情包：让安安举牌，或为 13 位角色搭配审判选项和魔法图标。

## 功能特性

### 安安说
让不同表情的安安举着写了你想说的话的素描本

**用法**: `安安说 [文本] [表情]`

**可用表情**: 害羞, 生气, 病娇, 无语, 开心

**别名**: `anan说`, `anansays`

**示例**:
```
安安说 吾辈现在不想说话
安安说 吾辈命令你现在【猛击自己的魔丸一百下】 生气
```

### 审判表情包
每行写一个选项，最多 10 项，每张图最多 3 项，超出自动分页。右侧显示你当前选中的角色。

**用法**: `【疑问/反驳/伪证/赞同/魔法:[角色名]】[文本]`

**类型**: 疑问, 反驳, 伪证, 赞同, 魔法

**魔法图标**：使用下方[角色列表](#切换角色)中的中文名。例如，`【魔法:诺亚】` 只指定该选项的图标，不切换右侧立绘。

**示例**:
```
【伪证】我和艾玛不是恋人
【赞同】我们初中的时候就确认关系了
【魔法:诺亚】液体操控
```

### 切换角色
默认立绘为艾玛。保留艾玛和希罗的原图，新增的 11 张立绘按两人的半脸构图逐一调整了位置和缩放比例。

- `切换角色`：查看当前立绘和全部可选角色，不更改偏好。
- `切换角色 角色名`：切换右侧立绘。偏好按平台、会话和用户独立保存，重启后仍生效，兼容旧版的 `Ema` 和 `Hiro` 设置。

**可选角色**：艾玛、希罗、梅露露、诺亚、汉娜、奈叶香、亚里沙、米莉亚、雪莉、玛格、安安、可可、蕾雅

**示例**：先发送 `切换角色 玛格`，再单独发送 `【魔法:诺亚】液体操控`。图片右侧是玛格，选项旁是诺亚的魔法图标。

![13 位角色的审判半脸立绘与切换名称](assets/trial/portraits.jpg)

### 帮助命令
查看完整的使用说明

**用法**: `魔裁帮助`

**别名**: `manosaba帮助`, `魔裁help`

## 安装方法

### 从插件市场安装
在 AstrBot 插件市场中搜索并安装 `astrbot_plugin_manosaba_memes`

### 手动安装
1. 下载 Release 中的插件 ZIP，在 AstrBot 的插件管理页面选择从文件安装
2. ZIP 内目录名及 metadata 名称均为 `astrbot_plugin_manosaba_memes`
3. 如已有同名插件，先保留备份，并按 AstrBot 管理界面流程处理重复目录


## 小贴士

- 在文本中输入 `\n` 可以换行
- 配对的 `【内容】` 去掉括号并将内容渲染成紫色；配对的 `[内容]` 保留括号并将内容渲染成紫色，未配对括号按原文显示
- 安安说可用已知表情名作末尾简写（如 `安安说 你好 开心`），也可明确写 `安安说 你好 表情=开心`；未知的简写按正文处理，显式值须为支持的表情名
- 例如，`安安说 你好 火星脸` 会把“火星脸”当作正文并使用默认表情；`安安说 你好 表情=火星脸` 会因显式表情名无效而提示错误
- 安安文本最多 300 字，每个审判选项最多 200 字；已识别的审判输入若含错误行会提示行号，空行会被忽略
- 安安命令后的表情名支持普通空格、全角空格和制表符分隔
- 审判格式每行一项，行内换行请使用字面量 `\n`；直接发送以 `【疑问】` 等开头的消息即可

## 依赖

- `sketchbook-py>=1.2.1,<2.0.0`
- `Pillow>=10.4.0,<13`
- `regex>=2024.11.6`

## 开发信息

- **插件名称**: astrbot_plugin_manosaba_memes
- **版本**: v0.0.6
- **更新记录**: [CHANGELOG.md](CHANGELOG.md)
- **作者**: 祁筱欣
- **仓库**: https://github.com/xiaomizhoubaobei/astrbot_plugin_manosaba-memes
- **基于**: [nonebot-plugin-manosaba-memes](https://github.com/zhaomaoniu/nonebot-plugin-manosaba-memes)

## 致谢

- 感谢 [TY_Ling](https://github.com/TY_Ling) 提出了写这个插件的想法
- 感谢 [Mythos_404](https://github.com/Mythos-404) 编写了高效又好用的绘图库 sketchbook-py
- 感谢 [Acacia](https://github.com/Acacia-997) 制作了魔法少女ノ魔女裁判
- 新增的 11 张审判立绘由 Manosaba Character Extracter（MCE）从游戏素材合成并裁切，游戏美术归原权利人所有。运行插件时无需安装 MCE。

## 许可证

本项目基于 GNU Affero General Public License v3.0 (AGPL-3.0) 开源。

## 相关链接

- [AstrBot 官方文档](https://docs.astrbot.app/)
- [原版 NoneBot 插件](https://github.com/zhaomaoniu/nonebot-plugin-manosaba-memes)

## 构建与测试

`build_release.py` 会检查模块名、全部 13 张角色立绘等必需文件、emoji 索引与素材哈希，生成包含绘图模块、图片、字体及许可文件的完整安装包：

```shell
python build_release.py --output dist/astrbot_plugin_manosaba_memes.zip
```

在独立环境中安装开发与测试依赖后执行测试与覆盖率报告：

```shell
python -m pip install -r requirements-dev.txt
python -m tests.run_coverage
```

也可直接用 `python -m pytest -q` 跑全部用例。测试真实调用 sketchbook/Pillow 绘图，
AstrBot 事件和消息组件使用接口替身；覆盖角色偏好、分页、输入校验、图片结果生命周期、
emoji 混排、发布包完整性（`tests/test_build_release.py`）及 Windows 字体文件释放。
这些测试不替代 AstrBot 平台适配器的真实消息发送测试。

## Noto 2D emoji

安安举牌与审判选项均支持中文和 Unicode emoji 混排，例如：

```text
/安安说 我喜欢你🐖 开心
/安安说 🐖❤️👍🏻\n🇨🇳👨‍👩‍👧‍👦1️⃣
【赞同】我喜欢你🐖
【疑问】今天【开心🥰】
```

emoji 固定使用 Google Noto 2D 彩色图像，生成后的图片在手机和电脑显示一致。
中文字体沿用原素材；纯文字仍走原来的 sketchbook 渲染路径。
带 emoji 的文字由 Pillow 进行字形测量、自动缩放、换行、基线对齐和透明图片混排，
高亮只改变文字颜色，emoji 保留原来的彩色外观。安安混排最大字号为 60 像素。
ZWJ 家庭、肤色、国旗和键帽按完整字素处理，未收录组合显示 `[表情]`。

- 内置 4004 张图片，4012 个序列映射（含别名），运行时不请求 CDN 或其他网络服务。
- 素材固定于 `googlefonts/noto-emoji` 提交 `e20cbc2bbec1926686be9f9bee7d1d2cfa1fea0e`。
- 使用 `2D/png/128`；地区旗帜从同提交的 waved SVG 预先转换为 PNG。
- 图片及旗帜来源说明、许可、逐文件 SHA-256 和映射在 `assets/noto_emoji/`。
- 构建前核对素材清单和哈希，避免发布包丢失 emoji 文件。
- 本次支持 Unicode emoji；QQ 专属 `face` 消息段和收藏贴纸不是这套素材，未新增支持。

重新导入素材时，在开发环境额外安装 `resvg-py==0.5.0`，再运行：

```powershell
python tools/vendor_noto.py <上述提交的本地Noto源码目录>
```

该工具只用于构建素材，不是运行依赖。发布包已包含转换好的图片。
