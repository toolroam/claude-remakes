# claude-remakes

> **闪烁提醒**：`mech-flight-six-opus/opus-4-6.html` 的画面会连续闪烁，对闪光敏感的不要打开。

用 Claude 复做的小东西：看到别人用某个模型做了一个演示，本号用 Claude 做同题或相近的小版本，记下用的模型、提示词、时长、Token 与按标价折算的花费、哪里没做成。

每个文件夹是一件成品，原样放模型写出的文件，没有手改。

| 文件夹 | 是什么 | 在线打开 | 记录 |
|---|---|---|---|
| `mech-flight/` | 机甲飞行射击网页小游戏，单个 HTML，不用任何外部库 | https://toolroam.github.io/claude-remakes/mech-flight/ （加 `?demo=1` 看自动演示） | 见下 |
| `starship-catch/` | 星舰第 16 次飞行的两级回收示意动画，60 秒，时间轴可拖可变速；同一份提示词，两个模型各一版，都是单个 HTML | Opus 5.6：https://toolroam.github.io/claude-remakes/starship-catch/opus-5-6.html <br> Fable 5.2：https://toolroam.github.io/claude-remakes/starship-catch/fable-5-2.html | 见下 |
| `mech-flight-six-opus/` | 2026 年六代 Opus 用同一份提示词各写一个机甲飞行小游戏，都是单个 HTML。**注意：Opus 4.6 那个画面会连续闪烁，对闪光敏感的不要打开** | Opus 4.7：https://toolroam.github.io/claude-remakes/mech-flight-six-opus/opus-4-7.html <br> Opus 4.8：https://toolroam.github.io/claude-remakes/mech-flight-six-opus/opus-4-8.html <br> Opus 5：https://toolroam.github.io/claude-remakes/mech-flight-six-opus/opus-5.html <br> Opus 5.5：https://toolroam.github.io/claude-remakes/mech-flight-six-opus/opus-5-5.html <br> Opus 5.6：https://toolroam.github.io/claude-remakes/mech-flight-six-opus/opus-5-6.html <br> （加 `?demo=1` 看自动演示；Opus 4.6 不给直接打开的地址） | 见下 |
| `new-year-bell/` | 34 秒动画「古钟视角的新年钟声」的提示词，这里只放提示词，不放成片；倒计时和 2027 烟花是后期另加的，不在里面 | 成片：https://x.com/toolroam/status/2138653604001284297 | 见 [`new-year-bell/PROMPT.md`](new-year-bell/PROMPT.md) |

## mech-flight

- 模型：Claude Opus 5.5，Claude Code 命令行非交互运行，只放行读、写、改文件三样工具，不联网、不能运行代码。
- 两轮：第一轮写游戏 8 分 37 秒，输出 53,797 Token，按 API 标价折 2.17 美元；无头浏览器截图停在开局。第二轮把截图结果告诉它，修了 3 分 52 秒，输出 22,533 Token，折 0.89 美元。合计 3.07 美元（订阅登录，美元数为按标价折算）。
- 提示词：[`mech-flight/PROMPT.md`](mech-flight/PROMPT.md)。
- 操作：WASD 或方向键移动，空格射击，Shift 冲刺，R 重开。
- 已知问题：机甲占画面左下一大块，有时挡住前方障碍。

2026-12-14，@toolroam。

## starship-catch

示意动画，不按比例，不是实拍画面。与 SpaceX 无关，没有用它的标志与影像。

- 运行：Claude Code 命令行非交互运行，思考档位 medium，只放行读、写、改文件；同一天各跑完一次，没有给修改意见。

| 模型 | 用时 | 按 API 标价折算 | 输出 Token | 行数 |
|---|---|---|---|---|
| Claude Opus 5.6 | 10 分 09 秒 | 2.28 美元 | 72,493 | 855 |
| Claude Fable 5.2 | 15 分 12 秒 | 4.85 美元 | 85,058 | 981 |

- 提示词：[`starship-catch/PROMPT.md`](starship-catch/PROMPT.md)。
- 时间线：取自 SpaceX 第 16 次飞行页（spacex.com/launches/starship-flight-16），官方注明均为约数。
- 已知问题：漏了起飞约 26 分钟时的入轨点火（提示词里没给）；一级接住后停在哪、几台发动机在工作，是模型自己安排的示意。

2026-12-23，@toolroam。

## mech-flight-six-opus

2026 年的六代 Opus，同一份提示词，各跑一次，没有给修改意见。成品原样放，没有手改。

- 运行：Claude Code 命令行非交互运行，只放行读、写、改文件，不联网，模型没法自己试运行。思考档位用 Claude Code 对各型号的默认档。

| 模型 | 思考档位 | 用时 | 按 API 标价折算 | 输出 Token | 行数 |
|---|---|---|---|---|---|
| Claude Opus 4.6（[文件](https://github.com/toolroam/claude-remakes/blob/main/mech-flight-six-opus/opus-4-6.html)，**会连续闪烁**） | high | 35 分 54 秒 | 4.62 美元 | 124,971 | 888 |
| Claude Opus 4.7 | xhigh | 11 分 01 秒 | 3.55 美元 | 59,525 | 872 |
| Claude Opus 4.8 | high | 4 分 19 秒 | 1.00 美元 | 19,914 | 651 |
| Claude Opus 5 | high | 10 分 23 秒 | 2.89 美元 | 47,642 | 809 |
| Claude Opus 5.5 | medium | 9 分 57 秒 | 1.96 美元 | 64,357 | 767 |
| Claude Opus 5.6 | medium | 9 分 21 秒 | 2.45 美元 | 71,422 | 1,071 |

- 提示词：[`mech-flight-six-opus/PROMPT.md`](mech-flight-six-opus/PROMPT.md)。
- 操作：WASD 或方向键移动，空格射击，Shift 冲刺，R 重开。
- 用时受同时运行影响，只作参考：前四代是四个同时跑，5.5 和 5.6 是六个同时跑的那次。
- 已知问题：Opus 4.6 的画面常被大色块盖住，还会连续闪烁；Opus 5 写到 30 轮上限被停，成品能玩。声音没听，手机上没试。
- Opus 5.6 那个用浏览器的 localStorage 记最高分，只存在自己的浏览器里。

2026-12-31，@toolroam。

## 许可证

MIT，见 `LICENSE`。
