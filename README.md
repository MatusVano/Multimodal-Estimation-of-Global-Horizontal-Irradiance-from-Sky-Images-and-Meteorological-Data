# Data splits for "Multimodal Estimation of Global Horizontal Irradiance from Sky Images and Meteorological Data"

This repository contains the train/validation/test splits used in the experiments of the paper
**"Multimodal Estimation of Global Horizontal Irradiance from Sky Images and Meteorological Data"**.

## Original dataset

The experiments use the **SkyCam** dataset (Alpnach station):

- Dataset: https://github.com/entavelis/SkyCam

**This repository does not include the SkyCam images or measurements.** To get the data, contact the dataset authors as described in the link above.

## Files

| File | Description |
|---|---|
| `splits/train_split.csv` | training set |
| `splits/validation_split.csv` | validation set |
| `splits/test_split.csv` | test set |

Each file has two columns:

```
date,time
2018-01-03,07:18:00
2018-01-03,07:18:10
...
```

- `date` is in `YYYY-MM-DD` format.
- `time` is in `HH:MM:SS` format and in **UTC**
