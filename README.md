![A regular infrared pulse and a distorted red trace illustrate how one PPG window can receive a higher quality score for heart rate than for oxygen saturation.](./ppg-sqi.gif)

[Watch the 12-second animation](https://raw.githubusercontent.com/Ahmed-Reda-SILO/Parameter-Specific-PPG-SQI/main/ppg-sqi.gif) · [View the static diagram](./ppg-sqi.png)

# Parameter-Specific Signal Quality Index Optimization for Wearable PPG Sensing

**Ahmed Reda Mohamed** · **Ali Hussein Muqaibel** · **Muneer A. Al-Absi**  
King Fahd University of Petroleum and Minerals · Dhahran, Saudi Arabia

[Study findings](#what-the-study-found) · [Potential applications](#potential-applications) · [Research access](#research-access)

## Why assess signal quality separately?

A wearable can detect a regular pulse even when its red and infrared signals disagree. **Should it keep the heart rate reading and flag the oxygen saturation reading?**

The study used photoplethysmography (PPG) recorded from both index fingers. Each recording window receives a separate signal quality index (SQI) for heart rate (HR) and oxygen saturation (SpO₂). The scores determine which readings to retain. The underlying estimates stay unchanged.

<details>
<summary><strong>See how 90% coverage can lead to different selections</strong></summary>

![Illustrative example with ten windows. HR retains all except H. SpO₂ retains all except D. Both retain nine windows.](./window-selection.gif)

A shared ranking would omit the same window for both measurements. Separate rankings can preserve a useful HR reading when the corresponding SpO₂ reading ranks poorly, or vice versa.

The animations use illustrative signals and scores. A low score alone does not establish that a reading is inaccurate.

</details>

## What the study found

**The HR score gave the most weight to pulse regularity. The SpO₂ score gave the most weight to correlation between the red and infrared waveforms.** Using the weights optimized for one measurement to select readings for the other increased error in both directions.

<details>
<summary><strong>How were the scores evaluated?</strong></summary>

The comparison held the fraction of retained readings constant across models. This lets us ask whether a score selects better readings when every model keeps the same amount of data.

The study included ten participants under stationary and controlled hand-motion conditions. In nested leave-one-participant-out validation, the root-mean-square error decreased relative to equal weighting for both measurements. Only the HR reduction had a 95% confidence interval that excluded zero.

Errors describe agreement with the SP-20 pulse oximeter. The preferred coverage may change with the motion protocol.

</details>

## Potential applications

These examples are design ideas for future evaluation.

| Setting | How separate scores could help |
| --- | --- |
| Smart rings and watches | Keep displaying HR while prompting the wearer to repeat an SpO₂ reading. |
| Remote monitoring | Show which measurement has gaps so a reviewer can interpret each trend separately. |
| Multi-site PPG | Select the preferred sensing site independently for HR and SpO₂. |
| Embedded devices | Test whether a smaller set of features can reduce computation while preserving measurement quality. |

## Research access

The analysis code and participant recordings are not publicly distributed.

<details>
<summary><strong>How to request access or propose a collaboration</strong></summary>

[Email Ahmed Reda Mohamed](mailto:ahmed.mohamed@kfupm.edu.sa?subject=PPG%20SQI%20access%20inquiry&body=Name%20and%20affiliation%3A%20%0D%0AResearch%20purpose%3A%20%0D%0AMaterials%20requested%3A%20%0D%0AIntended%20use%3A%20) with your affiliation, research purpose, requested materials, and intended use.

Requests are reviewed individually. Any sharing is subject to institutional requirements and, for participant data, the scope of consent and ethics approval. Please keep requests private and leave participant information out of GitHub issues.

</details>
