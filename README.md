# 西瓜合成 · Suika 类水果合成小游戏

扔水果，同类相撞就合成更大一级；两颗西瓜撞在一起能清屏加分；堆过红线罐子就满。纯前端网页游戏，点开就玩，不用装 App，手机横屏体验最好。

## 在线试玩

https://ji989.github.io/suika-watermelon/

> 国内访问 GitHub Pages 偶尔会慢，打不开时可以换用豆包托管镜像。

## 玩法

- 按住屏幕左右移动选位置，松手投下水果
- 同类水果相撞合成更大的一级
- 两颗西瓜相撞 → 清屏并额外加分
- 水果堆过罐口红线 → 本局结束，可立刻重开

## 技术说明

- `index.html` 是构建产物：单文件内联全部 JS / CSS / 音频 / 图片资源，可直接双击打开或丢到任意静态托管
- 原始工程源码为 TypeScript + Vite + 开源 Liko 引擎，仓库只放可玩产物
- 部署：GitHub Actions 抓取最新构建的 `index.html`，提交进仓库并用 GitHub Pages 发布

## 更新游戏

在 Actions 里手动运行 `Deploy game to GitHub Pages`（workflow_dispatch），或往 `main` 推一次提交，工作流会重新拉取最新构建产物、覆盖 `index.html` 并刷新 Pages。
