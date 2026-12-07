# 智检安车 · 运维决策小助手

> 把两个创新突破做成**打开网页就能用**的可交互原型：
> ① 轴温跨站预测与分级预警（提前 2–3 站）
> ② 灰盒世界模型剩余安全里程推演（限速换里程）

## 在线访问

**https://xz18078151342-ops.github.io/zhijian/**

手机扫码直达：

![二维码](qr.png)

## 这一版做了什么

- **① 轴温跨站预测**：物理热平衡基线 + 岭回归残差网络 + 残差趋势外推（TFT 多步预测的等效实现），输出未来 3 站温度轨迹与 90% 区间；按 L1 正常 / L2 关注 / L3 预警 / L4 限速 / L5 扣停 分级。回测 1134 个预测点：区间覆盖率 90.9%，相对“越限才报警”平均提前 20.6 km。
- **② 剩余里程推演**：幂律退化 ODE（越接近到限退化越快）+ 环境残差项 + 1400 次蒙特卡洛，给 P5/P50/P90 区间与限速方案；`ns=2.35` 与工程基线 `2.04` 对比复算出“降速收益被低估 15.9%≈16%”。
- **③ 数据底座**：28 条运用限度原文、102 条部件故障分布、公开数据集口径（XJTU-SY / CWRU / NASA IMS / PRONOSTIA）、包络谱特征频率实时计算。

## 深链接（答辩一键切场景）

| 链接 | 内容 |
|---|---|
| `#home` | 首页 |
| `#temp?train=CR402` | 轴温异常车（L5 扣停） |
| `#temp?train=CR404` | 传感器虚接车（识别为“疑似误报”） |
| `#rul?preset=1` | 高阶多边形 23.4 dB（立即旋修） |
| `#rul?preset=3` | 限值边缘车（限速护送 / 就近入库） |
| `#data` | 数据底座 |

## 技术形态

单文件 `index.html`（约 200 KB），模型全部在浏览器内实时计算，**无后端、无外部依赖、断网可用**；`.nojekyll` 关闭 Jekyll 以保证构建稳定。

## 部署与更新

站点由本地一键脚本通过 GitHub REST API 发布（不需要本机装 git）：

```powershell
# 双击 tools\deploy-zhijian.bat，或：
powershell -ExecutionPolicy Bypass -File tools\deploy-zhijian.ps1           # 仅发布当前 index.html
powershell -ExecutionPolicy Bypass -File tools\deploy-zhijian.ps1 -Rebuild  # 先重新打包再发布
```

脚本幂等：仓库 / Pages 已存在则复用，文件内容未变则跳过提交。

## 边界声明

演示数据由物理模型生成，用于展示算法流程与界面，**不可直接用于行车安全决策**；接入实测数据后需重新标定并做现场验证。

数据源：动车组运用限度(3).xls（2025 版）· 智检安车 PPT/PDF · XJTU-SY / CWRU / NASA IMS / PRONOSTIA 等公开数据集。
