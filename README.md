# 一、密度项机制
## 1.密度项与正确性的关联
<img width="1651" height="911" alt="密度与正确性的关联关系" src="https://github.com/user-attachments/assets/eaaa27fc-2e05-488a-bf5a-8fd879d704d7" />
图中展示了不同 self-quality 水平下，候选框重叠密度与预测正确性的关系。

横轴 D1–D5 表示在每个 self-quality 区间内，按密度从低到高划分的五个等数量组；纵轴为正确候选框比例，其中 correct 定义为候选框与同图像、同类别 GT 的 IoU ≥ 0.5。
三条曲线分别对应 self-quality 为 [0.4, 0.6)、[0.6, 0.8) 和 [0.8, 1.0] 的候选框。

合成曲线展示了一种假设趋势：在自身质量相近时，候选框重叠密度越高，正确候选框比例越低，提示密度可能提供额外的可靠性线索

## 2.密度项消融实验
<img width="819" height="157" alt="消融密度与冲突" src="https://github.com/user-attachments/assets/0645f825-0a84-44bf-8bf1-07e0a21482e7" />

表中比较了 DIOR 10% 标注、关闭 ASCR 设置下，不同可靠性建模方式在各目标密度子集上的检测性能。按照表中示例数值，DCPR 相比 ET 的整体 AP50 提高了 1.2 个百分点，在低、中、高密度子集上分别提高了 0.8、1.1 和 1.6 个百分点，同时优于仅加入密度项或冲突项的配置。该示例呈现了两项联合建模可能带来互补收益、且高密度场景改善更明显的预期趋势。

密度子集：统计每个 GT 在一定邻域内的其他 GT 数量，邻域范围结合目标尺度确定；再将图像内各 GT 的邻居数量取平均，作为图像拥挤分数，据此划分低、中、高三个子集。

# 二、冲突项机制
<img width="429" height="287" alt="消融不同冲突项" src="https://github.com/user-attachments/assets/52588a6d-7726-49de-8dc6-eef70aa5354d" />

为了研究 DCPR 中不同冲突项的贡献，我们在 DIOR 数据集的 10% 标注比例下开展消融实验。所有实验配置均保留密度项，以独立分析冲突建模的作用。通过比较各个冲突项及其不同组合，评估其各自的贡献与互补性。

# 三、伪标签正确性
<img width="500" height="125" alt="伪标签正确性" src="https://github.com/user-attachments/assets/c46c3e9a-17af-459a-9a18-f46f37a92939" />


固定同一个教师模型，在 DIOR 验证集上生成候选框。从同一批粗筛后的 pre-NMS 候选框计算两种分数，再用原始分数执行一次 NMS。完整 DCPR 按论文的高阈值规则确定 $K_0$，随后两组分别按各自的分数排序，在 NMS 后的结果中取前 $K_0$ 个框。预测框与同图、同类别的真值框按 IoU 从高到低做一对一匹配，IoU 达到 0.5 的匹配计为真阳性。表中精度为 $TP/K$。

在实际高阈值对应的保留数量 $K_0$ 下，完整 DCPR 的伪标签精度为 86.40%，比原始分数高 2.20 个百分点，说明在伪标签数量相同的条件下，DCPR有助于将更多正确的候选框排到前面。

# 四、消融实验
<img width="418" height="202" alt="DCPR系数消融" src="https://github.com/user-attachments/assets/4ddd9835-85d9-458d-a08c-411f03fbbb06" />
<img width="393" height="201" alt="IOU阈值消融" src="https://github.com/user-attachments/assets/e13faa90-fe4b-4094-bc1f-bbd62e19ce34" />
<img width="363" height="174" alt="损失系数消融" src="https://github.com/user-attachments/assets/bef13d41-7be6-49cc-a14c-a6ee3c282034" />
