# AO3 章节配乐与浮动歌词

[安装或更新读者脚本](https://xinyanwang93-prog.github.io/ao3-lyrics/ao3-lyrics.user.js)

如已安装旧版，请在脚本管理器中检查更新并刷新章节。新版使用按歌名整理的媒体路径。配乐提示会在对应文字进入屏幕中央区域时出现，点击“播放配乐”即可播放。拍立得仍由点击正文中的“茄子”触发。

## 文件与命名

| 位置 | 用途 |
| --- | --- |
| `ao3-lyrics.user.js` | 保持安装与自动更新地址不变 |
| `media/音乐/` | MP3 和 LRC 使用相同的歌曲原名，保留大小写和空格 |
| `media/图片/` | 用触发词或画面内容加动画类型命名，例如 `茄子-拍立得.png` |

## 当前曲目

| 歌名 | 艺人 | 文件 |
| --- | --- | --- |
| And Then is Heard No More | Mili | [音频](media/音乐/And%20Then%20is%20Heard%20No%20More.mp3) · [歌词](media/音乐/And%20Then%20is%20Heard%20No%20More.lrc) |
| What a Time To Be Alive | Fall Out Boy | [音频](media/音乐/What%20a%20Time%20To%20Be%20Alive.mp3) · [歌词](media/音乐/What%20a%20Time%20To%20Be%20Alive.lrc) |

## 更新预设

编辑前先读取仓库中的最新脚本。使用真实歌名，重名时可附上艺人或版本。图片使用有含义的动画名称，避免相机编号、时间戳或随机字符串。修改文件名时同步更新对应的 `audio`、`lyrics` 或 `image`，路径从 `media/` 下一级开始填写。发布后等待 GitHub Pages 部署完成，再从原安装链接更新。
