# Supplementary Materials for OART
## 1. Category-wise Performance Comparison
### 1.1 Results on DIOR with 10% Labeled Data
<img width="1718" height="243" alt="分类别对比实验" src="https://github.com/user-attachments/assets/6d0cec56-1ac2-4658-b742-cd575adc5b1c" />


## 2. Pseudo-label Reliability Analysis
### 2.1 Relationship Between Reliability Scores and Pseudo-label Correctness

<p align="center">
<img width="400" height="100" alt="伪标签正确性" src="https://github.com/user-attachments/assets/c46c3e9a-17af-459a-9a18-f46f37a92939" />
</p>

We use a fixed teacher model to generate candidate boxes on the DIOR validation set. Both scoring strategies are applied to the same set of pre-filtered pre-NMS candidates, followed by a single NMS operation using the original scores. The reference retention count $K_0$ is determined by the high-threshold assignment rule of the full DCPR described in the paper. The post-NMS candidates are then ranked according to their respective scores, and the top $K_0$ candidates are retained for each strategy. Predicted boxes are matched one-to-one with GT boxes of the same category in the same image in descending order of IoU. Matches with an IoU of at least 0.5 are counted as true positives. Precision is calculated as $TP/K$。

At the retention count $K_0$ corresponding to the actual high threshold, the full DCPR achieves a pseudo-label precision of 86.47%, outperforming the original scoring strategy by 2.24 percentage points. This result indicates that DCPR helps rank more correct candidates higher while retaining the same number of pseudo-labels.

### 2.2 Visualization of Pseudo-label Reliability

<p align="center">
<img width="800" height="913" alt="dcpr_reliability_visualization_compress" src="https://github.com/user-attachments/assets/d9b74c4e-2e29-43dd-8546-90006b083863" />
</p>

Using ship scenes from the DIOR dataset, the figure illustrates how DCPR incorporates neighboring candidates to assess pseudo-label reliability. Solid boxes denote the current candidates, while white dashed boxes indicate the pre-NMS neighbors whose IoU with the current candidate exceeds the specified threshold and which contribute to reliability estimation.

In Fig. (a), the current box closely fits the ship, and all three neighboring candidates have low self-quality scores. Consequently, the reliability score decreases only moderately from 0.91 to 0.72. In Fig. (b), the current box misses the bow, whereas a high-scoring neighbor covers the entire ship. The localization discrepancy between the two boxes reduces the score from 0.87 to 0.32. In Fig. (c), the current box covers both the ship and the dock and overlaps with four neighboring candidates. This example exhibits the highest neighborhood density and conflict level among the three cases, resulting in a substantial score reduction from 0.86 to 0.10.

These examples illustrate that candidates with similar initial self-quality scores can be assigned different reliability levels depending on the self-quality of their neighbors and the localization discrepancies between them.

## 3. Analysis of Candidate Density
### 3.1 Relationship Between Candidate Density and Prediction Correctness

<p align="center">
<img width="816" height="450" alt="密度与正确性的关联关系" src="https://github.com/user-attachments/assets/eaaa27fc-2e05-488a-bf5a-8fd879d704d7" />
</p>

The figure illustrates the relationship between candidate overlap density and prediction correctness at different self-quality levels.

The horizontal axis (D1–D5) represents five equal-sized groups ranked by increasing overlap density within each self-quality interval. The vertical axis denotes the proportion of correct candidates, where a candidate is considered correct if its IoU with a ground-truth (GT) box of the same category in the same image is at least 0.5. The three curves correspond to candidates with self-quality scores in [0.4, 0.6), [0.6, 0.8), and [0.8, 1.0], respectively.

The synthetic curves illustrate a hypothetical trend in which the proportion of correct candidates decreases as candidate overlap density increases at comparable self-quality levels, suggesting that density may provide additional cues for reliability estimation.

### 3.2 Ablation Study on Density and Conflict Terms

<p align="center">
<img width="819" height="157" alt="消融密度与冲突" src="https://github.com/user-attachments/assets/0645f825-0a84-44bf-8bf1-07e0a21482e7" />
</p>

The table compares the detection performance of different reliability modeling strategies across object density subsets on DIOR with 10% labeled data and ASCR disabled. Based on the illustrative results, DCPR improves the overall AP₅₀ by 1.2 percentage points over ET, with gains of 0.8, 1.1, and 1.6 percentage points on the low-, medium-, and high-density subsets, respectively. It also outperforms configurations incorporating either the density or conflict term alone. These illustrative results reflect the expected trend that jointly modeling density and conflict may provide complementary benefits, with more pronounced improvements in high-density scenes.

Density subsets: For each GT object, the number of neighboring GT objects within a scale-dependent neighborhood is counted. The average neighbor count across all GT objects in each image is then used as the image-level crowding score, based on which images are divided into low-, medium-, and high-density subsets.

## 4. Analysis of Neighborhood Conflict
### 4.1 Ablation Study on Individual Conflict Terms

<p align="center">
<img width="429" height="287" alt="消融不同冲突项" src="https://github.com/user-attachments/assets/52588a6d-7726-49de-8dc6-eef70aa5354d" />
</p>

To investigate the contributions of different conflict terms in DCPR, we conduct ablation experiments on DIOR with 10% labeled data. The density term is retained in all experimental configurations to isolate the effect of conflict modeling. By comparing individual conflict terms and their various combinations, we evaluate their respective contributions and complementarity.

## 5. Hyperparameter Sensitivity Analysis

To evaluate the sensitivity of OART to key hyperparameters, we investigate the density and conflict penalty coefficients, the neighborhood IoU threshold in DCPR, and the loss weight of ASCR on DIOR with 10% labeled data.

### 5.1 Density and Conflict Penalty Coefficients

<p align="center">
<img width="418" height="202" alt="DCPR系数消融" src="https://github.com/user-attachments/assets/4ddd9835-85d9-458d-a08c-411f03fbbb06" />
</p>

In Eq. (9), $\alpha$ and $\beta$ control the penalty strengths of local candidate density and neighborhood conflict, respectively, in pseudo-label reliability estimation. We vary the two coefficients individually to evaluate the impact of incorporating neighborhood information on detection performance.

### 5.2 Neighborhood IoU Threshold

<p align="center">
<img width="369" height="200" alt="IOU阈值消融" src="https://github.com/user-attachments/assets/577cc272-eb4e-4e22-a86b-ab90e7ea519c" />
</p>

The threshold $tau_n& determines which pre-NMS candidates contribute to the computation of local density and neighborhood conflict. A lower threshold allows candidates with less overlap to participate in the computation, whereas a higher threshold restricts the neighborhood to candidates with greater overlap. By comparing detection accuracy across different thresholds, we evaluate the sensitivity of OART to the neighborhood size.

### 5.3 Scale Consistency Loss Weight

<p align="center">
<img width="363" height="174" alt="损失系数消融" src="https://github.com/user-attachments/assets/bef13d41-7be6-49cc-a14c-a6ee3c282034" />
</p>

We fix the detection loss weight $\lambda_1$ and vary only the scale consistency loss weight $\lambda_2$. With the default weight configuration of the full OART framework, the two metrics reach 74.0% and 52.1%, respectively.


