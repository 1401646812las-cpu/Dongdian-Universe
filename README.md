# 东电宇宙

从同一张东北电力大学校园平面图出发，四个版本给出了四种逛校园的方式。你可以在石头楼前等一场雨，沿着上课的路散步，飞到操场上空，也可以和同伴在停电的校园里寻找出口。

[下载游戏与 Blender 工程](https://github.com/1401646812las-cpu/Dongdian-Universe/releases/tag/v1.0) · [在线选一个世界](https://neepu.lianxing.me/)

| 作品 | 玩法 |
| --- | --- |
| [像素东电](https://dongdiangu.lianxing.me/) | 从 408 宿舍出发，探索校园、收集五件圣器、和朋友合影 |
| [云上东电](https://sky.lianxing.me/) | 从空中游览双校区，在高清与轻量场景间选择 |
| [恐怖东电](https://horror.lianxing.me/) | 在夜色里躲避追逐、抢修发电机，独自或与好友一起撤离 |
| [唯美东电](https://hd.lianxing.me/) | 跟随像素角色走进立体校园，欣赏樱花和夜间灯光 |

## 分项下载

四个网页游戏可以独立下载。模型包含春日、夕照和校园运镜等 7 个场景，可单独编辑与渲染。

| 下载 | 大小 | 入口目录或软件 |
| --- | ---: | --- |
| [像素东电](https://github.com/1401646812las-cpu/Dongdian-Universe/releases/download/v1.0/NEEPU-Pixel.zip) | 15.8 MB | `site-final` |
| [云上东电](https://github.com/1401646812las-cpu/Dongdian-Universe/releases/download/v1.0/NEEPU-Sky.zip) | 244.5 MB | `.` |
| [恐怖东电](https://github.com/1401646812las-cpu/Dongdian-Universe/releases/download/v1.0/NEEPU-Horror.zip) | 229.6 MB | `site` |
| [唯美东电](https://github.com/1401646812las-cpu/Dongdian-Universe/releases/download/v1.0/NEEPU-Weimei.zip) | 100.4 MB | `.` |
| [Blender 双校区工程](https://github.com/1401646812las-cpu/Dongdian-Universe/releases/download/v1.0/NEEPU-Blender.7z) | 560.6 MB | `Blender 5.0` |

## 本地游玩

完整解压游戏 ZIP，在解压目录打开终端。安装 Python 3 后运行对应命令，浏览器访问 [本机入口](http://127.0.0.1:8765/)。一次启动一个游戏，按 Ctrl+C 停止。

| 游戏 | 启动命令 |
| --- | --- |
| 像素东电 | `python -m http.server 8765 --bind 127.0.0.1 --directory site-final` |
| 云上东电、唯美东电 | `python -m http.server 8765 --bind 127.0.0.1` |
| 恐怖东电 | `python -m http.server 8765 --bind 127.0.0.1 --directory site` |

- 云上东电包含完整和手机轻量模型。轻量版可直接访问同目录下的 `lite.html`。
- 本地静态服务用于单人游玩。恐怖东电的联机启动方式见包内说明。像素东电好友房需要自行部署 Worker 与 Durable Objects，公共校园还需要配套计算服务。游戏包不包含线上玩家数据、留言后台或生产私钥。
- 解压 Blender 的 7z 包，用 Blender 5.0 打开 `NEEPU-Campus.blend`。建议预留至少 3 GB 可用磁盘空间。工程内嵌 199 张图片和 2 套字体。
- GitHub 自动生成的 Source code (zip) 只包含仓库文件。游戏和模型请使用上方链接。

> 说明：本项目为基于公开参考资料、示意图与局部坐标制作的风格化二次创作，非精确测绘模型，不包含原始测绘数据、GPS 坐标及周边非校园敏感区域数据。
