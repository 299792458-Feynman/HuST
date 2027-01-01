# 最小补充 · 计算记录

[返回实验](../README.md)

## results.json

<!-- hust-file {"name": "results.json", "sha256": "19793266088634d930f10ddcc559d3c971fe337efb3ab0447dbb0b759e87336e", "end": true} -->

```json
{
 "programs": [
  {
   "p": 1,
   "q": 1,
   "r": 1,
   "u": 0,
   "v": 1,
   "w": 2,
   "unseen": 4000
  },
  {
   "p": 1,
   "q": 2,
   "r": 1,
   "u": 0,
   "v": 1,
   "w": 1,
   "unseen": 4000
  }
 ],
 "motion_repairs": [
  {
   "extras": "PW",
   "inputs": "XPW",
   "coefficients": [
    0,
    1,
    2
   ],
   "works": true,
   "minimal": true
  },
  {
   "extras": "AW",
   "inputs": "XAW",
   "coefficients": [
    1,
    1,
    1
   ],
   "works": true,
   "minimal": true
  },
  {
   "extras": "PR-",
   "inputs": "XPR",
   "coefficients": [
    3,
    -3,
    1
   ],
   "works": true,
   "minimal": true
  },
  {
   "extras": "PA-",
   "inputs": "XPA",
   "coefficients": [
    2,
    -1,
    2
   ],
   "works": true,
   "minimal": true
  }
 ],
 "motion": [
  {
   "N": 4,
   "states": 10,
   "base": 7,
   "stable": 2,
   "refined": 10,
   "merge_rounds": 2,
   "split_rounds": 1
  },
  {
   "N": 8,
   "states": 18,
   "base": 13,
   "stable": 2,
   "refined": 18,
   "merge_rounds": 4,
   "split_rounds": 1
  },
  {
   "N": 16,
   "states": 34,
   "base": 25,
   "stable": 2,
   "refined": 34,
   "merge_rounds": 8,
   "split_rounds": 1
  },
  {
   "N": 32,
   "states": 66,
   "base": 49,
   "stable": 2,
   "refined": 66,
   "merge_rounds": 16,
   "split_rounds": 1
  },
  {
   "N": 64,
   "states": 130,
   "base": 97,
   "stable": 2,
   "refined": 130,
   "merge_rounds": 32,
   "split_rounds": 1
  }
 ],
 "S3": {
  "subgroups": 6,
  "normal": 3,
  "hist": {
   "0": 3,
   "1": 3
  }
 },
 "D4": {
  "subgroups": 10,
  "normal": 6,
  "hist": {
   "0": 6,
   "1": 4
  }
 },
 "S4": {
  "subgroups": 30,
  "normal": 4,
  "hist": {
   "0": 4,
   "1": 22,
   "2": 4
  }
 }
}
```
