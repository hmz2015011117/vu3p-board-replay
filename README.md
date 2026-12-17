# VU3P 板级实验室 · 从 PCB 布线到电路仿真

**[打开 PCB 布线回放](https://hmz2015011117.github.io/vu3p-board-replay/#all)　·　[打开电路仿真回放](https://hmz2015011117.github.io/vu3p-board-replay/#clock)**

给做过测板、第一次接触布线和仿真的读者。用浏览器就能看，也可以下载 `index.html`，双击离线播放。

| 想看什么 | 从这里开始 |
| --- | --- |
| 一对差分线从哪里走到哪里 | [画出 RX14 的 P、N 两根线](https://hmz2015011117.github.io/vu3p-board-replay/#rx)，点「看完 RX14 这一对」，接着看 [8 GHz 时的插入损耗](https://hmz2015011117.github.io/vu3p-board-replay/#pcie) |
| 为什么同一次跳变会穿过零线三次 | [看 U26 时钟](https://hmz2015011117.github.io/vu3p-board-replay/#clock)，点「停在第 3 次过零」 |
| 引脚电压和门限距离有什么区别 | [看 U21 地址线](https://hmz2015011117.github.io/vu3p-board-replay/#a4)，对比电压峰值和假定采样中心 |
| 电压表和电子负载分别能帮我们理解什么 | [静态调压](https://hmz2015011117.github.io/vu3p-board-replay/#dc) · [瞬态供电](https://hmz2015011117.github.io/vu3p-board-replay/#pdn) |

可暂停、单步、慢放、拖动进度条。布线图可拖动和缩放；在波形图上点选或横向拖动游标，查看对应读数。每章下方都写了测量思路和局限。

布线取自 Allegro R17 候选板的走线投影选段及 R16 / R17 修改记录。整板按类别重排，图形有取整和视觉放大。仿真回放来自已归档的 PSpice 结果及其派生统计，包含假设模型与对照方案。网页不运行求解器，结果不代表实板合格或可直接制板。
