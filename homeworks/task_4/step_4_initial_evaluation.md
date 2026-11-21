# Step 4: Initial Evaluation of the Baselines
## mohammad ali najafzadeh
**Project title:** Handwritten Digit Recognition (MADBase)

**Baselines evaluated:** majority class and uniform random guess (10 % per digit)

**Metrics:** accuracy, per-class precision / recall / F1, macro-F1, balanced accuracy, confusion matrix

## 9. Interpretation and limitations

### Observation -> reason -> conclusion

| Observation | Reason | Conclusion |
|---|---|---|
| Both baselines score about 10 % accuracy | The ten classes are almost balanced, and neither baseline looks at the image | 10 % is the floor; any real model must be far above it |
| Majority baseline: recall is 1 for one digit and 0 for all others, macro-F1 is about 0.02 | It always gives one answer | Same accuracy as random, but useless per class; macro-F1 and recall expose this |
| Uniform random: about 0.1 for precision, recall and F1 of every digit | Every digit gets an equal share of random answers | It is the "no information" reference for per-class metrics |
| Random accuracy varies by about +/- 0.3 % between seeds | It follows a binomial distribution with n = 9999 | Differences of a few tenths of a percent between random runs are luck, so we report the mean over 500 seeds |

### Limitations

- Because the dataset is balanced, these baselines are weak (about 10 %). They prove that a model learned something, but not that it learned something *good*; a stronger reference (for example k-NN on raw pixels) can be added in a later step.
- The dataset has one missing image in class 0 (and the test set has 9999 images), so the classes are not exactly equal; this changes the numbers only in the fourth decimal.
- The majority class is chosen from the training data; if the classes were exactly tied the smallest digit would be used.
- The random baseline depends on the seed; the reported single run uses `SEED = 0`, and the 500-run average is the number to quote.
