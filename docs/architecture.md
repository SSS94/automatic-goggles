# 系统架构与多仓库规划

## 核心原则
**每个项目/管线独立一个 Git 仓库，父目录不执行 `git init`。**

## 仓库拓扑
```text
F:\dev\
├── games\
│   ├── fog-block-puzzle\        (独立仓库，主线)
│   └── jelly-game\              (独立仓库，新项目)
├── pipelines\
│   ├── art-pipeline\            (独立仓库)
│   └── deploy\                  (独立仓库，后建)
└── shared\
    └── godot-mcp\               (独立仓库，共享插件)
