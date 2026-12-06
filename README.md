# STO: Supplementary Materials

STO: A Semantic-Guided Test-Time Optimizer for Sparse Inertial Human Pose Estimation.  
This repository provides supplementary experimental results addressing the reviewers' comments.

## Supplementary Experimental Results (PDF)

A consistently formatted PDF version containing the same results is available [here](./STO-supplementary.pdf).

## Supplementary Experimental Results
**Full-dataset results (759E).** We provide full-dataset results across different backbones. Table 1 shows consistent error reduction, indicating strong cross-backbone generalization of STO.

<center>Table 1 Results on full-dataset with different sparse-IMU estimators.</center>

|      Method       |   SIP  Err(°) ↓   |  Ang Err (°) ↓   |  Pos Err (cm) ↓   |
| :---------------: | :---------------: | :--------------: | :---------------: |
|    TransPose*     |       13.65       |       8.05       |       5.01        |
| TransPose* + Ours | **12.55**(↓8.06%) | **7.85**(↓2.48%) | **4.56**(↓8.98%)  |
|      DynaIP*      |       13.28       |       4.83       |       4.39        |
|  DynaIP* + Ours   | **12.06**(↓9.19%) | **4.61**(↓4.55%) | **3.93**(↓10.48%) |
|      ProbIP*      |       14.43       |       7.47       |       4.91        |
|  ProbIP* + Ours   | **13.09**(↓9.29%) | **7.24**(↓3.08%) | **4.42**(↓9.98%)  |



**Significance tests (759E).** We performed two-sided subject-cluster sign-flip tests on all sequences (12 subject clusters). Holm correction was applied to control false positives from multiple testing. The results showed that all comparisons remaining significant after correction (p < 0.05), supporting STO’s effectiveness across backbones.

<center>Table 2. Holm-adjusted results on full-dataset.</center>

|  Backbone  |    Metric     | Mean difference Δ (95% CI) | Holm-adjusted p |
| :--------: | :-----------: | :------------------------: | :-------------: |
| TransPose* |    SIP (°)    |    −1.10 [−1.45, −0.65]    |      0.012      |
| TransPose* |  Global (°)   |    −0.20 [−0.26, −0.13]    |      0.012      |
| TransPose* | Position (cm) |    −0.45 [−0.58, −0.28]    |      0.004      |
|  DynaIP*   |    SIP (°)    |    −1.23 [−1.60, −0.78]    |      0.021      |
|   DynaIP   |  Global (°)   |    −0.21 [−0.28, −0.14]    |      0.021      |
|   DynaIP   | Position (cm) |    −0.46 [−0.58, −0.29]    |      0.021      |
|  ProbIP*   |    SIP (°)    |    −1.33 [−1.70, −0.89]    |      0.021      |
|   ProbIP   |  Global (°)   |    −0.23 [−0.29, −0.15]    |      0.021      |
|   ProbIP   | Position (cm) |    −0.49 [−0.62, −0.32]    |      0.021      |

*Note: Δ = STO − Baseline; negative values indicate improvement.*



**Temporal continuity (34BD, 3823).** We add three rotation-domain metrics: joint angular-velocity variation (JAVV), joint angular-acceleration variation (JAAV), and boundary discontinuity error (BDE). Compared with removing the temporal constraints, the full method achieves mean reductions of 34.26%, 31.05%, and 20.03% in JAVV, JAAV, and BDE, respectively, supporting improved temporal smoothness and boundary continuity.

<center>Table 3. Temporal-loss ablations on full-dataset.</center>

|   **Variant**    | JAVV（°/s²） | JAAV（10³ °/s³） | BDE（°） |
| :--------------: | :----------: | :--------------: | :------: |
|       Raw        |   1465.74    |      110.16      |   0.98   |
|  w/o $L_{temp}$  |   1489.14    |      113.73      |   0.97   |
| w/o $L_{smooth}$ |    988.92    |      79.49       |   0.77   |
|  w/o $L_{bvel}$  |   1917.45    |      184.10      |   1.00   |
|  w/o $L_{bacc}$  |   1334.62    |      113.78      |   0.92   |
|       Ours       |  **978.95**  |    **78.42**     | **0.77** |



**Semantic automation (34BD).** Multichannel IMU time series require dedicated alignment with language. Existing vision-LLMs are not directly applicable, leaving semantic automation as future work.



**Reference generation (34BD, 3823).** Simple templates require manually defined joint angles and motion rules for each action, whereas MotionCLIP generates references directly from text. These references initialize inertial optimization to reduce the risk of poor local solutions. Table 4 compares single-stage optimization (without semantic priors) against STO, demonstrating the effectiveness of MotionCLIP.

<center>Table 4. Comparison of STO and single-stage optimization.</center>

|    Method    | SIP  Err(°) ↓ | Ang Err (°) ↓ | Pos Err (cm) ↓ |
| :----------: | :-----------: | :-----------: | :------------: |
|     Raw      |     13.28     |     4.83      |      4.39      |
| Single-stage |     13.29     |     4.83      |      4.40      |
|     STO      |   **12.06**   |   **4.61**    |    **3.93**    |



**Rotation blending (3823).** Eq. (1) balances semantic correction and motion fidelity through weighted blending. Periodic motions such as walking use smaller weights to limit phase-mismatch artifacts, as motivated by prior work[1]; nonperiodic motions use larger weights. We additionally tested SLERP, which correctly handles the ±179° case and yields similar final errors, leaving our conclusions unchanged.

<center>Table 5. Comparison of rotation blending methods.</center>

| Blending method | SIP  Err(°) ↓ | Ang Err (°) ↓ | Pos Err (cm) ↓ |
| :-------------: | :-----------: | :-----------: | :------------: |
|      Ours       |  **14.2515**  |  **5.2891**   |     4.6043     |
|      SLERP      |    14.2536    |    5.2893     |   **4.6041**   |


**Runtime (3823).** We re-measured the total time of the entire pipeline on an NVIDIA RTX A6000. The original 5.19 ms/frame includes full-dataset refinement and internal alignment. Adding reference generation and pre-cache alignment brings the total to 6.45 ms/frame.



**Experimental details (34BD, 3823)** Table 6 reports sequence counts and Stage-I activation rates by dataset, showing a higher fraction selected for semantic correction in unseen datasets. AnDy and CIP contain 165/30 and 243/45 training/test sequences, respectively, with no subject overlap. References use target-pose holding, uniform resampling, tiling, or phase matching against the initial prediction. Stage-II-only sequences use temporal losses over the entire sequence, with smoothness, boundary-velocity, and boundary-acceleration weights of (0.03, 0.05, 0.03).

<center>Table 6. Statistics of Stage I Activation across Datasets.</center>

|      Dataset      | Total Sequences | Stage I Enabled | Stage II Only |
| :---------------: | :-------------: | :-------------: | :-----------: |
|    Andy (seen)    |       30        |    0 (0.00%)    |      30       |
|    CIP (seen)     |       45        |   7 (15.56%)    |      38       |
| DIP-IMU (unseen)  |       19        |   11 (57.89%)   |       8       |
|  UNIPD (unseen)   |       96        |   56 (58.33%)   |      40       |
| Virginia (unseen) |        6        |   5 (83.33%)    |       1       |
|     **Total**     |     **196**     | **79 (40.31%)** |    **117**    |

## References

[1] Daniel Holden, Taku Komura, and Jun Saito. Phase-functioned neural networks for character control. *ACM Transactions on Graphics*, 36(4): 1–13, 2017.
