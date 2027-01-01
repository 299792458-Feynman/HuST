# tree-single.json

[返回目录](README.md)

四人最优二值树

<!-- hust-inverse {"name": "data/tree-single.json", "sha256": "af4b78f7361cf15655221d0f942e4e0ecd6446b7debf50ea24f1dd0e048a690f", "crlf": true} -->

```json
{
 "target": 1,
 "budget": 2,
 "yes": {
  "target": 1,
  "budget": 1,
  "yes": {
   "profile": [
    1,
    2,
    3,
    4
   ]
  },
  "no": {
   "profile": [
    2,
    4,
    1,
    3
   ]
  },
  "count": 2
 },
 "no": {
  "target": 1,
  "budget": 3,
  "yes": {
   "profile": [
    3,
    1,
    4,
    2
   ]
  },
  "no": {
   "profile": [
    4,
    3,
    2,
    1
   ]
  },
  "count": 2
 },
 "count": 4
}
```
