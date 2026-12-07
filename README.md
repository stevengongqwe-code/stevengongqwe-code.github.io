# 蛇变 MUTASNAKE (`stevengongqwe-code.github.io`)

`stevengongqwe-code.github.io` 个人 GitHub Pages 主页仓库，当前托管零外部依赖的单文件策略肉鸽贪吃蛇小游戏 **《蛇变 MUTASNAKE》**。

- **在线试玩**：https://stevengongqwe-code.github.io/（自动跳转至 `./mutasnake/`）

## 游戏机制与特性

- **基因构筑与部位联动**：内置 **20 种基因**（红/绿/蓝/金/紫体系），包含主动攻击加成、剧毒反伤、回血续航、护甲减伤与经济增益，通过蛇身序列与背包组合形成构筑。
- **三幕区域与关底挑战**：覆盖 **3 个区域、9 个关卡**（`1-1` 至 `3-3`），包含普通障碍、熔岩地形、小怪对抗与关底 Boss 战。
- **零构建纯原生实现**：全部 HTML / CSS / JavaScript 封装在单个 `mutasnake/index.html` 中，不依赖任何第三方库、CDN 或后端接口，兼容桌面键盘（方向键 / WASD）与移动端触屏。

## 仓库结构

```text
├── .nojekyll               # 禁用 GitHub Pages Jekyll 处理
├── index.html              # 根路径入口（重定向至 ./mutasnake/）
├── mutasnake/index.html    # 《蛇变 MUTASNAKE》完整游戏页面
└── .github/workflows/ci.yml # HTML 结构、跳转目标与内联 JS 语法检查
```

## 本地预览与校验

```bash
python3 -m http.server 8000 --bind 127.0.0.1
# 打开 http://127.0.0.1:8000/mutasnake/
```

## 版权声明

《蛇变 MUTASNAKE》为原创游戏项目，游戏代码、玩法设计与素材保留所有权利（All Rights Reserved），未经授权不开放开源许可。
