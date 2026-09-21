# Interactive Name Quiz

一个纯前端的中文互动小游戏：输入名字后，浏览器使用确定性的本地计算生成一份趣味化结果。项目没有后端，不会上传输入内容。

## Features

- 原生 HTML、CSS、JavaScript 单文件实现。
- 移动端友好的响应式布局和结果动画。
- 相同输入得到相同结果，便于演示和测试。
- 无第三方运行时依赖、无账号、无外部音频或广告跳转。

## Run locally

直接打开 `index.html` 即可。也可以在仓库目录启动任意静态文件服务器，例如：

```bash
python -m http.server 8000
```

然后访问 `http://localhost:8000`。

## Demo steps

1. 输入任意中文或英文名字。
2. 点击“立即启动”。
3. 查看分数、称号和说明，点击“换个人测”重新开始。

## Notes

这是一个轻量 hobby project，结果仅供娱乐。当前版本使用表单输入参与本地计算，不代表真实检测或心理测评。仓库不包含外部媒体资源；如果未来添加图片、字体或音频，请先确认授权并在 README 中注明来源。

## Suggested portfolio name

`interactive-name-quiz` 比原仓库名更能说明项目内容；改名需要单独确认，当前版本不自动改名。
