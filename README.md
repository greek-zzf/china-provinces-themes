# 中国省份主题 China Provinces Themes

[English](README.en.md)

给 Antigravity 桌面版做的 68 个主题：34 个省级地区，每个一暗一亮，配当地地标的插画壁纸。

![preview](previews/hero.jpg)

> 图片是壁纸的渲染预览，不是应用内截图。

## 要求

Antigravity 桌面版 v2.42.0 或更高。

## 安装

从 [Releases](https://github.com/greek-zzf/china-provinces-themes/releases/latest) 下载其中一个压缩包到“下载”文件夹：

- `china-provinces-themes-1.0.0.zip` — Home 壁纸带动画
- `china-provinces-themes-1.0.0-static.zip` — 全部静态，省电

macOS / Linux:
```sh
mkdir -p ~/.gemini/config/plugins && unzip -o ~/Downloads/china-provinces-themes-1.0.0.zip -d ~/.gemini/config/plugins/
```
Windows (PowerShell):
```powershell
Expand-Archive -Force "$env:USERPROFILE\Downloads\china-provinces-themes-1.0.0.zip" "$env:USERPROFILE\.gemini\config\plugins"
```

然后完全退出 Antigravity 再打开，进入 Settings > Appearance 选择主题。

用静态版时，把命令里的文件名换成带 `-static` 的那个。两个版本的文件夹名相同，后装的会覆盖先装的。

直接克隆仓库的话，把 `plugins/` 里的三个文件夹复制到插件目录即可。

**卸载**：删掉插件目录里的三个 `china-provinces-*` 文件夹。

## 为什么分成三个插件

实测中一个插件只显示出 32 个主题，所以按地区拆成三个。可以只装需要的那个。

## 动画与耗电

动画版的 Home 壁纸会持续占用 CPU（在没有显卡的测试环境里约为 1.1 个核心，实际电脑未测）。介意的话请用静态版。Chat 壁纸两个版本都是静态的。

## 地区与主题

### `china-provinces-north` — 北方：华北、东北、西北

![north](previews/north.jpg)

| 地区 | 主题 |
|---|---|
| 北京 | 紫禁初雪 |
| 天津 | 海河夜航 |
| 河北 | 长城烽火 |
| 山西 | 平遥琉璃 |
| 内蒙古 | 草原星河 |
| 辽宁 | 红海滩 |
| 吉林 | 雾凇天池 |
| 黑龙江 | 冰城极光 |
| 陕西 | 长安灯火 |
| 甘肃 | 敦煌飞天 |
| 青海 | 天空之镜 |
| 宁夏 | 大漠黄河 |
| 新疆 | 天山雪湖 |

### `china-provinces-east` — 华东与华中

![east](previews/east.jpg)

| 地区 | 主题 |
|---|---|
| 上海 | 外滩梧桐 |
| 江苏 | 园林听雨 |
| 浙江 | 西湖烟雨 |
| 安徽 | 徽州水墨 |
| 福建 | 土楼茶香 |
| 江西 | 青花瓷韵 |
| 山东 | 泰山观日 |
| 河南 | 洛阳牡丹 |
| 湖北 | 荆楚漆韵 |
| 湖南 | 峰林湘西 |

### `china-provinces-south` — 南方与港澳台：华南、西南、港澳台

![south](previews/south.jpg)

| 地区 | 主题 |
|---|---|
| 广东 | 木棉骑楼 |
| 广西 | 漓江渔火 |
| 海南 | 椰风海韵 |
| 重庆 | 山城雾夜 |
| 四川 | 熊猫竹海 |
| 贵州 | 苗岭蜡染 |
| 云南 | 彩云洱海 |
| 西藏 | 雪域经幡 |
| 香港 | 维港霓虹 |
| 澳门 | 葡韵街巷 |
| 台湾 | 阿里山云海 |

## 授权

© 2026 Felix。采用 [CC BY-NC 4.0](LICENSE)：可以免费使用、修改和分享，须署名，**禁止商用**。

插画在 AI（Claude）辅助下制作。本项目与 Google 没有关联，也未获其认可。
