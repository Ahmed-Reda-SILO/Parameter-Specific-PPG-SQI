![A regular infrared pulse and a distorted red trace illustrate how one PPG window can receive a higher quality score for heart rate than for oxygen saturation.](./ppg-sqi.gif)

[Watch the 12-second animation](https://raw.githubusercontent.com/Ahmed-Reda-SILO/Parameter-Specific-PPG-SQI/main/ppg-sqi.gif) · [View the static diagram](./ppg-sqi.png)

# Parameter-Specific Signal Quality Index Optimization for Wearable PPG Sensing

**Ahmed Reda Mohamed** · **Ali Hussein Muqaibel** · **Muneer A. Al-Absi**  
King Fahd University of Petroleum and Minerals · Dhahran, Saudi Arabia

[Research inquiries](mailto:ahmed.mohamed@kfupm.edu.sa?subject=Wearable%20PPG%20research%20inquiry) · [Access information](#research-access)

## Why two quality scores?

A wearable sensor can pick up a regular pulse even when its red and infrared signals disagree. **Should it keep the heart rate reading and flag the oxygen saturation reading?**

Each window of photoplethysmography (PPG) data receives two quality scores. Separate signal quality indices (SQIs) rank windows for heart rate and oxygen saturation. The underlying heart rate and oxygen saturation estimates stay unchanged.

<details>
<summary><strong>What changes when one channel gets noisy?</strong></summary>

In this example, the infrared trace keeps a regular rhythm while part of the red trace is distorted. The two quality scores respond differently.

- **The heart rate (HR) score** uses the regularity of the pulse as a key quality cue.
- **The oxygen saturation (SpO₂) score** gives more weight to how closely the red and infrared waveforms track each other.

The waveforms and gauges are illustrative. They show why a window may rank higher for one measurement than the other. A low score alone does not establish that a reading is inaccurate.

</details>

## Research access

The analysis code and participant recordings are not publicly distributed.

<details>
<summary><strong>How to request access or propose a collaboration</strong></summary>

[Email Ahmed Reda Mohamed](mailto:ahmed.mohamed@kfupm.edu.sa?subject=PPG%20SQI%20access%20inquiry&body=Name%20and%20affiliation%3A%20%0D%0AResearch%20purpose%3A%20%0D%0AMaterials%20requested%3A%20%0D%0AIntended%20use%3A%20) with your affiliation, research purpose, requested materials, and intended use.

Requests are reviewed individually. Any sharing is subject to institutional requirements and, for participant data, the scope of consent and ethics approval. Please keep requests private and leave participant information out of GitHub issues.

</details>
