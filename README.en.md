# China Provinces Themes 中国省份主题

[中文](README.md)

68 themes for the Antigravity desktop app: a dark and a light theme for each of 34 province-level regions, with illustrated wallpapers of local landmarks. Theme names inside the app are in Chinese.

![preview](previews/hero.jpg)

> These are renderings of the wallpapers, not screenshots of the app.

## Requirements

Antigravity desktop app v2.42.0 or later.

## Install

Download one zip from [Releases](https://github.com/greek-zzf/china-provinces-themes/releases/latest) into your Downloads folder:

- `china-provinces-themes-1.0.0.zip` — animated Home wallpapers
- `china-provinces-themes-1.0.0-static.zip` — no animation, lower CPU use

macOS / Linux:
```sh
mkdir -p ~/.gemini/config/plugins && unzip -o ~/Downloads/china-provinces-themes-1.0.0.zip -d ~/.gemini/config/plugins/
```
Windows (PowerShell):
```powershell
Expand-Archive -Force "$env:USERPROFILE\Downloads\china-provinces-themes-1.0.0.zip" "$env:USERPROFILE\.gemini\config\plugins"
```

Quit Antigravity completely, reopen it, then pick a theme under Settings > Appearance.

For the static build, use the `-static` file name in the command. Both builds use the same folder names, so the one installed last wins.

If you cloned the repository, copy the three folders in `plugins/` into the plugin directory.

**Uninstall:** delete the three `china-provinces-*` folders.

## Why three plugins

A single plugin only showed 32 themes in testing, so the set is split by region. Install just the ones you want.

## Animation and CPU

Animated Home wallpapers use CPU all the time (about 1.1 cores in a test environment with no GPU; not measured on real hardware). Use the static build if that matters. Chat wallpapers are static in both builds.

## Regions and themes

### `china-provinces-north` — North, Northeast and Northwest

![north](previews/north.jpg)

| Region | Theme |
|---|---|
| Beijing 北京 | Forbidden City snow |
| Tianjin 天津 | Haihe night cruise |
| Hebei 河北 | Great Wall beacons |
| Shanxi 山西 | Pingyao glaze |
| Inner Mongolia 内蒙古 | Grassland galaxy |
| Liaoning 辽宁 | Red Beach |
| Jilin 吉林 | Rime at Heaven Lake |
| Heilongjiang 黑龙江 | Ice city aurora |
| Shaanxi 陕西 | Chang'an lanterns |
| Gansu 甘肃 | Dunhuang apsara |
| Qinghai 青海 | Mirror of the sky |
| Ningxia 宁夏 | Desert and Yellow River |
| Xinjiang 新疆 | Tianshan snow lake |

### `china-provinces-east` — East and Central

![east](previews/east.jpg)

| Region | Theme |
|---|---|
| Shanghai 上海 | The Bund |
| Jiangsu 江苏 | Garden in the rain |
| Zhejiang 浙江 | West Lake mist |
| Anhui 安徽 | Huizhou ink |
| Fujian 福建 | Tulou and tea |
| Jiangxi 江西 | Blue and white porcelain |
| Shandong 山东 | Sunrise on Mount Tai |
| Henan 河南 | Luoyang peonies |
| Hubei 湖北 | Chu lacquerware |
| Hunan 湖南 | Peaks of Xiangxi |

### `china-provinces-south` — South, Southwest, Hong Kong, Macau and Taiwan

![south](previews/south.jpg)

| Region | Theme |
|---|---|
| Guangdong 广东 | Kapok and arcades |
| Guangxi 广西 | Li River fishing lights |
| Hainan 海南 | Coconut breeze |
| Chongqing 重庆 | Mountain city mist |
| Sichuan 四川 | Pandas in bamboo |
| Guizhou 贵州 | Batik of the Miao hills |
| Yunnan 云南 | Rosy clouds over Erhai |
| Xizang (Tibet) 西藏 | Snowland prayer flags |
| Hong Kong 香港 | Victoria Harbour neon |
| Macau 澳门 | Portuguese-style lanes |
| Taiwan 台湾 | Alishan sea of clouds |

## License

© 2026 Felix. [CC BY-NC 4.0](LICENSE): free to use, adapt and share with attribution, **not for commercial use**.

Artwork was created with AI assistance (Claude). This project is not affiliated with or endorsed by Google.
