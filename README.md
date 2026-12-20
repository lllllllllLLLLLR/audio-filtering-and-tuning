# Digital filters and a guitar tuner

How can a recording reveal whether a string is in tune? The audio experiments connect filtering and frequency analysis to guitar tuning. A second set of examples explores filtering in images.

## What’s inside

- **Lab 3** (`XuanruDai_RanLu_Lab3.ipynb`) & **Lab 4** (`RanLu_XuanruDai_Lab4.ipynb`) — covering digital filtering with FIR/IIR delays.
- **Task 1 — FIR delay** (`task1_fir_delay.ipynb`) — FIR filter design & signal delay.
- **Task 2 — IIR delay** (`task2_iir_delay.ipynb`) — IIR filter design & delay compensation.
- **Task 3 — Image filtering** (`task3_image_filtering.ipynb`) — spatial filtering on images.
- **Guitar tuner** (`guitar_tuner_analysis.ipynb`) — frequency analysis of guitar strings, plus `update_real_data.py` to regenerate real recordings.

## Quick start

```bash
pip install numpy scipy matplotlib librosa soundfile jupyter
jupyter notebook
```

## Layout

```
├── XuanruDai_RanLu_Lab3.ipynb
├── RanLu_XuanruDai_Lab4.ipynb
├── task1_fir_delay.ipynb
├── task2_iir_delay.ipynb
├── task3_image_filtering.ipynb
├── guitar_tuner_analysis.ipynb
├── update_real_data.py
└── data/            # real audio samples (wav) & test image
```
