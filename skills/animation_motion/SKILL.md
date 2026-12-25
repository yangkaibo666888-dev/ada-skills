# Motion React Animation

## 本地安装

- 上游仓库是 https://github.com/motiondivision/motion 。

- npm 包 motion@15.0.3 已装在 ~/workspace/animation-toolkit/node_modules，项目内用 `npm install motion`。

- 更新前先看上游 release 说明，升级后跑一遍本技能的验证步骤再交付。

## 什么时候用

- React 界面需要入场、布局变化、拖拽手势、共享元素过渡或离场动画时，这是首选。

- 纯静态页面只需轻量补间时用 Anime.js，渲染成视频文件时用 Remotion。

## 做法

- React 里从 `motion/react` 导入 motion 组件，用 initial、animate、exit 和 transition 描述状态，不要手写 requestAnimationFrame。

- 列表增删和路由切换用 AnimatePresence 包住，布局动画用 layout 属性并给共享元素稳定的 layoutId。

- 手势用 whileHover、whileTap、drag 和 dragConstraints，弹簧参数优先调 stiffness 与 damping 而不是固定时长。

- 滚动触发用 whileInView 或 useScroll，交付前检查 reduced motion 下界面仍可读可用。

## 容易踩的坑

- Motion+ 是付费的独立产品，不要把付费示例当免费 API 抄进项目。

- layout 动画和固定尺寸容器冲突时先查父级尺寸，不要靠加时长掩盖跳动。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Motion React Animation 上游仓库](https://github.com/motiondivision/motion) 是源码与文档出处，API 不确定时先查这里和本地已安装包的类型定义，不要凭旧教程猜。
