# Refrain · 爵士练唱室

面向手机和电脑的单声部练唱工具。打开网页即可试音，支持 12 个调、八度调整、变速、四种合成音色、AABA 分段循环和 WAV / MIDI 导出。

初始内容仅为大调音阶。Fats Waller 和 Anita O’Day 分别对应两个本机练习位置。程序不附带《Honeysuckle Rose》的录音、歌词或人声旋律。

## 在 GitHub Pages 上使用

1. 在 [GitHub](https://github.com/new) 创建空的公开仓库，如 `refrain-vocal`。已有同名仓库时请另取新名。
2. 把 `index.html` 放在仓库根目录并提交。可一起提交 `.nojekyll` 和这份说明。网页仅需要 `index.html`，请勿提交录音、导出文件或压缩包。
3. 在仓库的 **Settings → Pages** 中选择 **Deploy from a branch**，选择刚提交的分支（通常为 `main`）和 **/(root)**，点 **Save**。
4. 等构建完成，在 **Settings → Pages** 打开 **Visit site**。之后提交新版 `index.html` 就会更新网页。

[GitHub Pages 官方发布指南](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 练习

使用自己的录音时，在导入面板中试听，选择第一遍人声起止，必要时调整各段边界。核对原调和音符后，选择调、八度、音色、速度和段落。WAV 与试听使用相同的合成音色。MIDI 保存音符与速度，可用于编曲软件。

主旋律识别会受到乐队伴奏干扰。选用清唱或独立人声轨，通常更容易得到准确结果。所有录音分析均在浏览器内运行，程序将音符和设置保存在当前浏览器中。清除浏览数据会丢失本机记录，请及时导出。不同浏览器和设备之间不会自动同步。
