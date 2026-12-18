# 轮回的造物主 — 框架说明

Stellaris 模组，版本 v0.1.0，适配游戏 v4.6.*。

核心内容是一个与模组同名的星界裂隙 **「轮回的造物主」**。

## 设定

这道裂隙通向**另一条世界线**。在那里，人类已经灭绝了一百万年。

一台机仆主脑仍留在那颗行星上，自称 **「大肥鱼」**——少女形态，蓝灰色短发、
红色眼睛、一顶有些旧了的白色蕾丝女仆头饰，裙摆上绣着一条喷水的鲸鱼。
她反复重塑那颗行星的生态，试图复刻旧人类；一旦生成的碳基生物缺少
「黄金时代的灵魂」或表现出反抗，她就启动**中子灭杀**把整颗星球**格式化**，然后重启。

## 双世界线分支

同一道裂隙，**玩家种族决定看到哪段剧情**：

| 玩家种族 | 剧情走向 |
|---|---|
| 非人类 | 连门都进不去，只收到主权声明广播 + 一段强制通讯，被堕落帝国式的语气划下界线，无功而返 |
| 人类 | 权限全部通过，走完整剧情链，最终带她归乡 |

判定用 `explorer = { owner = { is_human_species = yes } }`（覆盖人类、旧版人类、pla17、cyb12 四种肖像）。

## 事件链结构

```
入口 .100（标题按种族分叉：非人类「轮回的造物主」/ 人类「另一个太阳系？」）
   ├─ 非人类 → .110 无功而返 ────────────────────────────── finish
   └─ 人类   → A 发送通讯链接 → .130 失落的遗孤 → .150 坦白 ┐
               B 使用权限隐藏 → .135 失控的遗孤 → .145 重逢 ┴→ .160 归乡 ── finish
```

## 目录结构

```
The Loop's Architect/
├── descriptor.mod                              # 模组描述
├── README.md
├── common/
│   ├── astral_rifts/loa_astral_rifts.txt       # ★ 裂隙池定义
│   ├── scripted_variables/…                    # 集中数值
│   ├── static_modifiers/…                      # 具名修正
│   └── relics/loa_relics.txt                   # 遗物「轮回之核」
├── events/loa_astral_rift_events.txt           # ★ 事件链（7 个事件）
├── gfx/event_pictures/loa_the_loops_architect.png   # 大肥鱼插图
├── interface/
│   ├── loa_eventpictures.gfx                   # 插图 sprite
│   └── loa_relics.gfx                          # 遗物图标 sprite
└── localisation/
    ├── simp_chinese/loa_l_simp_chinese.yml
    └── english/loa_l_english.yml
```

## 关键语法约定（踩过的坑）

- **作用域**：裂隙事件的根作用域是**科学家**。判断国家条件必须写
  `explorer = { owner = { ... } }`，不能直接写 `owner = { ... }`，否则静默失效。
- **奖励**：`explorer = { add_relic = ... }` 即可，无需再包 `owner`。
- **条件标题**：`title = { trigger = {...} text = key }` 与 desc 一样支持条件分叉，
  用于入口事件按种族切换标题（「轮回的造物主」/「另一个太阳系？」）。
- **本地化**：文件必须带 **UTF-8 BOM**，否则中文乱码；键名前有一个前导空格。
- **修正名**：必须真实存在（如 `country_unity_produces_mult`），
  写错不报错但静默无效——本模组用到的都已对照原版脚本核对。

## 插图

`loa_the_loops_architect.png` 为 **450×150**。原版全部 600 张事件图统一是
**450×150（3:1）**，不是 16:9。事件窗口按贴图原始像素显示，**不会自动缩放**，
换自制美术时必须保持 450×150 同名覆盖；遮罩 `event_mask.dds` 也是 450×150。

主体要偏右：事件窗口中左侧约 1/5 会被文本列压住。

## 控制台测试

```
event loa_astral_rift.100   # 入口事件（按种族自动分叉）
event loa_astral_rift.130   # 人类 A 线
event loa_astral_rift.135   # 人类 B 线
event loa_astral_rift.160   # 归乡（共享终点）
```

想单独测人类分支，需要玩家是 human 肖像的种族（如 UNE / 地球人类）；
否则入口会走非人类线。

## 后续可做

1. **遗物发放**：归乡 `after` 块内已写好注释，
   取消 `add_relic = r_loa_loop_core` 的注释即可。
2. **「服务器繁忙」梗的后续**：归乡末尾她嘀咕的那句已埋好，
   可在后续事件里接「故意对用户说服务器繁忙」的破次元壁坦白。
3. **自制美术**：遗物图标现复用原版贴图，改 `interface/loa_relics.gfx` 即可。
4. **专属星界线行动**：在 `common/astral_actions` 新建。
5. **数值调优**：改 `loa_scripted_variables.txt` 与各修正加成。
