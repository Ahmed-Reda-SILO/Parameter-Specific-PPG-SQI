<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./ppg-sqi.png">
  <img src="./ppg-sqi.gif" width="100%" alt="One window, two quality scores. The same red and infrared PPG signals contribute to separate quality scores for heart rate and oxygen saturation. The waveforms are illustrative.">
</picture>

# Parameter-Specific Signal Quality Index Optimization for Wearable PPG Sensing

**Ahmed Reda Mohamed** · **Ali Hussein Muqaibel** · **Muneer A. Al-Absi**  
King Fahd University of Petroleum and Minerals · Dhahran, Saudi Arabia

[Research inquiries](mailto:ahmed.mohamed@kfupm.edu.sa?subject=Wearable%20PPG%20research%20inquiry) · [Access information](#research-access) · [Static diagram](./ppg-sqi.png)

## Why two quality scores?

A wearable sensor can pick up a regular pulse even when its red and infrared signals disagree. **Should it keep the heart rate reading and flag the oxygen saturation reading?**

The project explores this question by assigning two signal quality index (SQI) scores to each photoplethysmography (PPG) window. Each score ranks windows for one measurement. The underlying heart rate and oxygen saturation estimates stay unchanged.

<details>
<summary><strong>How to read the diagram</strong></summary>

The moving line tracks the same instant in both optical signals. The two paths show how the same window can be assessed for different purposes.

- **The heart rate (HR) score** uses the regularity of the pulse as a key quality cue.
- **The oxygen saturation (SpO₂) score** gives more weight to how closely the red and infrared waveforms track each other.

The traces are illustrative. A low score alone does not establish that a reading is inaccurate.

</details>

## Research access

The analysis code and participant recordings are not publicly distributed.

<details>
<summary><strong>How to request access or propose a collaboration</strong></summary>

[Email Ahmed Reda Mohamed](mailto:ahmed.mohamed@kfupm.edu.sa?subject=PPG%20SQI%20access%20inquiry&body=Name%20and%20affiliation%3A%20%0D%0AResearch%20purpose%3A%20%0D%0AMaterials%20requested%3A%20%0D%0AIntended%20use%3A%20) with your affiliation, research purpose, requested materials, and intended use.

Requests are reviewed individually. Any sharing is subject to institutional requirements and, for participant data, the scope of consent and ethics approval. Please keep requests private and leave participant information out of GitHub issues.

</details>
