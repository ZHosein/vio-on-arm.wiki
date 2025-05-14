### Attempted adding priors to all landmarks

_(frames 45 to 266 of roomMap dataset)_

```
auto pointNoise = gtsam::noiseModel::Isotropic::Sigma(3, 0.01);
factorGraph.addPrior(gtsam::Symbol('l', ids[j]), initial_lj,pointNoise);
```

* fixes the estimates to the initial values; iSAM unable to make any significant adjustments to the estimates.
* initial estimates (using OpenCV's solvePnP) is not accurate enough.
* not a good solution

| ![image](https://github.com/user-attachments/assets/1537cf06-5d07-4837-aff6-af9fbc363124)  | ![image](https://github.com/user-attachments/assets/6e56197f-8c40-4175-becc-34407290a640) |
|:--:|:--:| 
| Initial estimate of tag poses (rgb axes) | final adjusted estimates of landmarks (purple) |

the purples estimates (shown right) are hidden under the tag poses on the left