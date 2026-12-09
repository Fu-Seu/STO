# STO: Supplementary Materials

STO: A Semantic-Guided Test-Time Optimizer for Sparse Inertial Human Pose Estimation.  
This repository provides supplementary experimental results addressing the reviewers' comments.

## Supplementary Experimental Results (PDF)

A consistently formatted PDF version containing the same results is available [here](./STO-supplementary.pdf).

## Supplementary Experimental Results
**Full-dataset results (759E).** We provide full-dataset results across different backbones. Table 1 shows consistent error reduction, indicating strong cross-backbone generalization of STO.

<p align="center">Table 1 Results on full-dataset with different sparse-IMU estimators.</p>

<table align="center">
  <thead>
    <tr>
      <th align="center">Method</th>
      <th align="center">SIP Err(°) ↓</th>
      <th align="center">Ang Err (°) ↓</th>
      <th align="center">Pos Err (cm) ↓</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">TransPose*</td>
      <td align="center">13.65</td>
      <td align="center">8.05</td>
      <td align="center">5.01</td>
    </tr>
    <tr>
      <td align="center">TransPose* + Ours</td>
      <td align="center"><strong>12.55</strong>(↓8.06%)</td>
      <td align="center"><strong>7.85</strong>(↓2.48%)</td>
      <td align="center"><strong>4.56</strong>(↓8.98%)</td>
    </tr>
    <tr>
      <td align="center">DynaIP*</td>
      <td align="center">13.28</td>
      <td align="center">4.83</td>
      <td align="center">4.39</td>
    </tr>
    <tr>
      <td align="center">DynaIP* + Ours</td>
      <td align="center"><strong>12.06</strong>(↓9.19%)</td>
      <td align="center"><strong>4.61</strong>(↓4.55%)</td>
      <td align="center"><strong>3.93</strong>(↓10.48%)</td>
    </tr>
    <tr>
      <td align="center">ProbIP*</td>
      <td align="center">14.43</td>
      <td align="center">7.47</td>
      <td align="center">4.91</td>
    </tr>
    <tr>
      <td align="center">ProbIP* + Ours</td>
      <td align="center"><strong>13.09</strong>(↓9.29%)</td>
      <td align="center"><strong>7.24</strong>(↓3.08%)</td>
      <td align="center"><strong>4.42</strong>(↓9.98%)</td>
    </tr>
  </tbody>
</table>



**Significance tests (759E).** We performed two-sided subject-cluster sign-flip tests on all sequences (12 subject clusters). Holm correction was applied to control false positives from multiple testing. The results showed that all comparisons remaining significant after correction (p < 0.05), supporting STO’s effectiveness across backbones.

<p align="center">Table 2. Holm-adjusted results on full-dataset.</p>

<table align="center">
  <thead>
    <tr>
      <th align="center">Backbone</th>
      <th align="center">Metric</th>
      <th align="center">Mean difference Δ (95% CI)</th>
      <th align="center">Holm-adjusted p</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">TransPose*</td>
      <td align="center">SIP Err(°)</td>
      <td align="center">−1.10 [−1.45, −0.65]</td>
      <td align="center">0.012</td>
    </tr>
    <tr>
      <td align="center">TransPose*</td>
      <td align="center">Ang Err (°)</td>
      <td align="center">−0.20 [−0.26, −0.13]</td>
      <td align="center">0.012</td>
    </tr>
    <tr>
      <td align="center">TransPose*</td>
      <td align="center">Pos Err (cm)</td>
      <td align="center">−0.45 [−0.58, −0.28]</td>
      <td align="center">0.004</td>
    </tr>
    <tr>
      <td align="center">DynaIP*</td>
      <td align="center">SIP Err (°)</td>
      <td align="center">−1.23 [−1.60, −0.78]</td>
      <td align="center">0.021</td>
    </tr>
    <tr>
      <td align="center">DynaIP*</td>
      <td align="center">Ang Err (°)</td>
      <td align="center">−0.21 [−0.28, −0.14]</td>
      <td align="center">0.021</td>
    </tr>
    <tr>
      <td align="center">DynaIP*</td>
      <td align="center">Pos Err (cm)</td>
      <td align="center">−0.46 [−0.58, −0.29]</td>
      <td align="center">0.021</td>
    </tr>
    <tr>
      <td align="center">ProbIP*</td>
      <td align="center">SIP Err (°)</td>
      <td align="center">−1.33 [−1.70, −0.89]</td>
      <td align="center">0.021</td>
    </tr>
    <tr>
      <td align="center">ProbIP*</td>
      <td align="center">Ang Err (°)</td>
      <td align="center">−0.23 [−0.29, −0.15]</td>
      <td align="center">0.021</td>
    </tr>
    <tr>
      <td align="center">ProbIP*</td>
      <td align="center">Pos Err (cm)</td>
      <td align="center">−0.49 [−0.62, −0.32]</td>
      <td align="center">0.021</td>
    </tr>
  </tbody>
</table>

*Note: Δ = STO − Baseline; negative values indicate improvement.*


**Temporal continuity metrics and ablation (34BD, 3823).** We add three rotation-domain metrics: joint angular-velocity variation (JAVV), joint angular-acceleration variation (JAAV), and boundary discontinuity error (BDE). Compared with removing the temporal constraints, the full method achieves mean reductions of 34.26%, 31.05%, and 20.62% in JAVV, JAAV, and BDE, respectively, supporting improved temporal smoothness and boundary continuity.

<p align="center">Table 3. Temporal-loss ablations on full-dataset.</p>

<table align="center">
  <thead>
    <tr>
      <th align="center">Variant</th>
      <th align="center">JAVV (°/s²) ↓</th>
      <th align="center">JAAV (10³ °/s³) ↓</th>
      <th align="center">BDE (°) ↓</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">Raw</td>
      <td align="center">1465.74</td>
      <td align="center">110.16</td>
      <td align="center">0.98</td>
    </tr>
    <tr>
      <td align="center">w/o <i>L</i><sub>temp</sub></td>
      <td align="center">1489.14</td>
      <td align="center">113.73</td>
      <td align="center">0.97</td>
    </tr>
    <tr>
      <td align="center">w/o <i>L</i><sub>smooth</sub></td>
      <td align="center">988.92</td>
      <td align="center">79.49</td>
      <td align="center">0.77</td>
    </tr>
    <tr>
      <td align="center">w/o <i>L</i><sub>bvel</sub></td>
      <td align="center">1917.45</td>
      <td align="center">184.10</td>
      <td align="center">1.00</td>
    </tr>
    <tr>
      <td align="center">w/o <i>L</i><sub>bacc</sub></td>
      <td align="center">1334.62</td>
      <td align="center">113.78</td>
      <td align="center">0.92</td>
    </tr>
    <tr>
      <td align="center">Ours</td>
      <td align="center"><strong>978.95</strong></td>
      <td align="center"><strong>78.42</strong></td>
      <td align="center"><strong>0.77</strong></td>
    </tr>
  </tbody>
</table>


**Semantic automation (34BD).** STO supports all semantically annotated sparse-IMU sequences and improves cross-domain generalization of different backbones. Its pipeline covers all input sequences.



**First-stage ablation (34BD, 3823).** Simple templates require manually defined joint angles and motion rules for each action, whereas MotionCLIP generates references directly from text. These references initialize inertial optimization to reduce the risk of poor local solutions. Table 4 compares single-stage optimization (without semantic priors) against STO, demonstrating the effectiveness of MotionCLIP.

<p align="center">Table 4. Comparison of STO and single-stage optimization.</p>

<table align="center">
  <thead>
    <tr>
      <th align="center">Method</th>
      <th align="center">SIP Err(°) ↓</th>
      <th align="center">Ang Err (°) ↓</th>
      <th align="center">Pos Err (cm) ↓</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">Raw</td>
      <td align="center">13.28</td>
      <td align="center">4.83</td>
      <td align="center">4.39</td>
    </tr>
    <tr>
      <td align="center">Single-stage</td>
      <td align="center">13.29</td>
      <td align="center">4.83</td>
      <td align="center">4.40</td>
    </tr>
    <tr>
      <td align="center">STO</td>
      <td align="center"><strong>12.06</strong></td>
      <td align="center"><strong>4.61</strong></td>
      <td align="center"><strong>3.93</strong></td>
    </tr>
  </tbody>
</table>




**Rotation blending (3823).** Eq. (1) balances semantic correction and motion fidelity through weighted blending. Periodic motions such as walking use smaller weights to limit phase-mismatch artifacts, as motivated by prior work[1]; nonperiodic motions use larger weights. We additionally tested SLERP, which correctly handles the ±179° case and yields similar final errors, leaving our conclusions unchanged.

<p align="center">Table 5. Comparison of rotation blending methods.</p>

<table align="center">
  <thead>
    <tr>
      <th align="center">Blending method</th>
      <th align="center">SIP Err(°) ↓</th>
      <th align="center">Ang Err (°) ↓</th>
      <th align="center">Pos Err (cm) ↓</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">Ours</td>
      <td align="center"><strong>14.2515</strong></td>
      <td align="center"><strong>5.2891</strong></td>
      <td align="center">4.6043</td>
    </tr>
    <tr>
      <td align="center">SLERP</td>
      <td align="center">14.2536</td>
      <td align="center">5.2893</td>
      <td align="center"><strong>4.6041</strong></td>
    </tr>
  </tbody>
</table>

**Runtime (3823).** We re-measured the total time of the entire pipeline on an NVIDIA RTX A6000. The original 5.19 ms/frame includes full-dataset refinement and internal alignment. Adding reference generation and pre-cache alignment brings the total to 6.45 ms/frame.



**Details (34BD, 3823)** Table 6 reports sequence counts and Stage-I activation rates by dataset, showing a higher fraction selected for semantic correction in unseen datasets. AnDy and CIP contain 165/30 and 243/45 training/test sequences, respectively, with no subject overlap. References use target-pose holding, uniform resampling, tiling, or phase matching against the initial prediction. Stage-II-only sequences use temporal losses over the entire sequence, with smoothness, boundary-velocity, and boundary-acceleration weights of (0.03, 0.05, 0.03).

<p align="center">Table 6. Statistics of Stage I Activation across Datasets.</p>

<table align="center">
  <thead>
    <tr>
      <th align="center">Dataset</th>
      <th align="center">Total Sequences</th>
      <th align="center">Stage I Enabled</th>
      <th align="center">Stage II Only</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">Andy (seen)</td>
      <td align="center">30</td>
      <td align="center">0 (0.00%)</td>
      <td align="center">30</td>
    </tr>
    <tr>
      <td align="center">CIP (seen)</td>
      <td align="center">45</td>
      <td align="center">7 (15.56%)</td>
      <td align="center">38</td>
    </tr>
    <tr>
      <td align="center">DIP-IMU (unseen)</td>
      <td align="center">19</td>
      <td align="center">11 (57.89%)</td>
      <td align="center">8</td>
    </tr>
    <tr>
      <td align="center">UNIPD (unseen)</td>
      <td align="center">96</td>
      <td align="center">56 (58.33%)</td>
      <td align="center">40</td>
    </tr>
    <tr>
      <td align="center">Virginia (unseen)</td>
      <td align="center">6</td>
      <td align="center">5 (83.33%)</td>
      <td align="center">1</td>
    </tr>
    <tr>
      <td align="center"><strong>Total</strong></td>
      <td align="center"><strong>196</strong></td>
      <td align="center"><strong>79 (40.31%)</strong></td>
      <td align="center"><strong>117</strong></td>
    </tr>
  </tbody>
</table>

## References

[1] Daniel Holden, Taku Komura, and Jun Saito. Phase-functioned neural networks for character control. *ACM Transactions on Graphics*, 36(4): 1–13, 2017.
