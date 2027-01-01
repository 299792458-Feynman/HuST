# tree-p5.json

[返回目录](README.md)

111 张成本表的最优二值树

<!-- hust-inverse {"name": "data/tree-p5.json", "sha256": "b62009fec8d6941fd7cd9ab2f4a62f6a305b5ebbf120127a197ea6b1f2d325fd", "crlf": true} -->

```json
{
 "target": 1,
 "budget": 2,
 "yes": {
  "target": 4,
  "budget": 2,
  "yes": {
   "target": 1,
   "budget": 1,
   "yes": {
    "target": 2,
    "budget": 1,
    "yes": {
     "target": 3,
     "budget": 1,
     "yes": {
      "target": 4,
      "budget": 1,
      "yes": {
       "profile": [
        1,
        1,
        1,
        1
       ]
      },
      "no": {
       "profile": [
        1,
        1,
        1,
        2
       ]
      },
      "count": 2
     },
     "no": {
      "target": 4,
      "budget": 1,
      "yes": {
       "profile": [
        1,
        1,
        2,
        1
       ]
      },
      "no": {
       "profile": [
        1,
        1,
        2,
        2
       ]
      },
      "count": 2
     },
     "count": 4
    },
    "no": {
     "target": 3,
     "budget": 1,
     "yes": {
      "target": 4,
      "budget": 1,
      "yes": {
       "profile": [
        1,
        2,
        1,
        1
       ]
      },
      "no": {
       "profile": [
        1,
        2,
        1,
        2
       ]
      },
      "count": 2
     },
     "no": {
      "target": 3,
      "budget": 2,
      "yes": {
       "target": 4,
       "budget": 1,
       "yes": {
        "profile": [
         1,
         2,
         2,
         1
        ]
       },
       "no": {
        "profile": [
         1,
         2,
         2,
         2
        ]
       },
       "count": 2
      },
      "no": {
       "profile": [
        1,
        2,
        3,
        2
       ]
      },
      "count": 3
     },
     "count": 5
    },
    "count": 9
   },
   "no": {
    "target": 2,
    "budget": 2,
    "yes": {
     "target": 2,
     "budget": 1,
     "yes": {
      "target": 3,
      "budget": 1,
      "yes": {
       "target": 4,
       "budget": 1,
       "yes": {
        "profile": [
         2,
         1,
         1,
         1
        ]
       },
       "no": {
        "profile": [
         2,
         1,
         1,
         2
        ]
       },
       "count": 2
      },
      "no": {
       "target": 3,
       "budget": 2,
       "yes": {
        "target": 4,
        "budget": 1,
        "yes": {
         "profile": [
          2,
          1,
          2,
          1
         ]
        },
        "no": {
         "profile": [
          2,
          1,
          2,
          2
         ]
        },
        "count": 2
       },
       "no": {
        "profile": [
         2,
         1,
         3,
         2
        ]
       },
       "count": 3
      },
      "count": 5
     },
     "no": {
      "target": 3,
      "budget": 1,
      "yes": {
       "target": 4,
       "budget": 1,
       "yes": {
        "profile": [
         2,
         2,
         1,
         1
        ]
       },
       "no": {
        "profile": [
         2,
         2,
         1,
         2
        ]
       },
       "count": 2
      },
      "no": {
       "target": 3,
       "budget": 2,
       "yes": {
        "target": 4,
        "budget": 1,
        "yes": {
         "profile": [
          2,
          2,
          2,
          1
         ]
        },
        "no": {
         "profile": [
          2,
          2,
          2,
          2
         ]
        },
        "count": 2
       },
       "no": {
        "target": 3,
        "budget": 3,
        "yes": {
         "profile": [
          2,
          2,
          3,
          2
         ]
        },
        "no": {
         "profile": [
          2,
          2,
          4,
          2
         ]
        },
        "count": 2
       },
       "count": 4
      },
      "count": 6
     },
     "count": 11
    },
    "no": {
     "target": 3,
     "budget": 2,
     "yes": {
      "target": 2,
      "budget": 3,
      "yes": {
       "target": 3,
       "budget": 1,
       "yes": {
        "profile": [
         2,
         3,
         1,
         2
        ]
       },
       "no": {
        "target": 4,
        "budget": 1,
        "yes": {
         "profile": [
          2,
          3,
          2,
          1
         ]
        },
        "no": {
         "profile": [
          2,
          3,
          2,
          2
         ]
        },
        "count": 2
       },
       "count": 3
      },
      "no": {
       "profile": [
        2,
        4,
        2,
        2
       ]
      },
      "count": 4
     },
     "no": {
      "target": 2,
      "budget": 3,
      "yes": {
       "target": 3,
       "budget": 3,
       "yes": {
        "profile": [
         2,
         3,
         3,
         2
        ]
       },
       "no": {
        "profile": [
         2,
         3,
         4,
         2
        ]
       },
       "count": 2
      },
      "no": {
       "target": 3,
       "budget": 3,
       "yes": {
        "profile": [
         2,
         4,
         3,
         2
        ]
       },
       "no": {
        "profile": [
         2,
         4,
         4,
         2
        ]
       },
       "count": 2
      },
      "count": 4
     },
     "count": 8
    },
    "count": 19
   },
   "count": 28
  },
  "no": {
   "target": 2,
   "budget": 2,
   "yes": {
    "target": 3,
    "budget": 2,
    "yes": {
     "target": 1,
     "budget": 1,
     "yes": {
      "profile": [
       1,
       2,
       2,
       3
      ]
     },
     "no": {
      "target": 3,
      "budget": 1,
      "yes": {
       "profile": [
        2,
        2,
        1,
        3
       ]
      },
      "no": {
       "target": 4,
       "budget": 3,
       "yes": {
        "profile": [
         2,
         2,
         2,
         3
        ]
       },
       "no": {
        "profile": [
         2,
         2,
         2,
         4
        ]
       },
       "count": 2
      },
      "count": 3
     },
     "count": 4
    },
    "no": {
     "target": 4,
     "budget": 3,
     "yes": {
      "target": 1,
      "budget": 1,
      "yes": {
       "profile": [
        1,
        2,
        3,
        3
       ]
      },
      "no": {
       "target": 3,
       "budget": 3,
       "yes": {
        "profile": [
         2,
         2,
         3,
         3
        ]
       },
       "no": {
        "profile": [
         2,
         2,
         4,
         3
        ]
       },
       "count": 2
      },
      "count": 3
     },
     "no": {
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
       "target": 3,
       "budget": 3,
       "yes": {
        "profile": [
         2,
         2,
         3,
         4
        ]
       },
       "no": {
        "profile": [
         2,
         2,
         4,
         4
        ]
       },
       "count": 2
      },
      "count": 3
     },
     "count": 6
    },
    "count": 10
   },
   "no": {
    "target": 2,
    "budget": 3,
    "yes": {
     "target": 3,
     "budget": 2,
     "yes": {
      "target": 3,
      "budget": 1,
      "yes": {
       "profile": [
        2,
        3,
        1,
        3
       ]
      },
      "no": {
       "target": 4,
       "budget": 3,
       "yes": {
        "profile": [
         2,
         3,
         2,
         3
        ]
       },
       "no": {
        "profile": [
         2,
         3,
         2,
         4
        ]
       },
       "count": 2
      },
      "count": 3
     },
     "no": {
      "target": 3,
      "budget": 3,
      "yes": {
       "target": 4,
       "budget": 3,
       "yes": {
        "profile": [
         2,
         3,
         3,
         3
        ]
       },
       "no": {
        "profile": [
         2,
         3,
         3,
         5
        ]
       },
       "count": 2
      },
      "no": {
       "target": 4,
       "budget": 3,
       "yes": {
        "profile": [
         2,
         3,
         5,
         3
        ]
       },
       "no": {
        "profile": [
         2,
         3,
         5,
         6
        ]
       },
       "count": 2
      },
      "count": 4
     },
     "count": 7
    },
    "no": {
     "target": 3,
     "budget": 2,
     "yes": {
      "target": 3,
      "budget": 1,
      "yes": {
       "profile": [
        2,
        4,
        1,
        3
       ]
      },
      "no": {
       "target": 4,
       "budget": 3,
       "yes": {
        "profile": [
         2,
         4,
         2,
         3
        ]
       },
       "no": {
        "profile": [
         2,
         4,
         2,
         4
        ]
       },
       "count": 2
      },
      "count": 3
     },
     "no": {
      "target": 3,
      "budget": 3,
      "yes": {
       "target": 4,
       "budget": 3,
       "yes": {
        "profile": [
         2,
         4,
         3,
         3
        ]
       },
       "no": {
        "profile": [
         2,
         4,
         3,
         5
        ]
       },
       "count": 2
      },
      "no": {
       "target": 4,
       "budget": 3,
       "yes": {
        "profile": [
         2,
         4,
         6,
         3
        ]
       },
       "no": {
        "profile": [
         2,
         4,
         6,
         8
        ]
       },
       "count": 2
      },
      "count": 4
     },
     "count": 7
    },
    "count": 14
   },
   "count": 24
  },
  "count": 52
 },
 "no": {
  "target": 1,
  "budget": 3,
  "yes": {
   "target": 4,
   "budget": 2,
   "yes": {
    "target": 2,
    "budget": 2,
    "yes": {
     "target": 2,
     "budget": 1,
     "yes": {
      "target": 3,
      "budget": 2,
      "yes": {
       "profile": [
        3,
        1,
        2,
        2
       ]
      },
      "no": {
       "target": 3,
       "budget": 3,
       "yes": {
        "profile": [
         3,
         1,
         3,
         2
        ]
       },
       "no": {
        "profile": [
         3,
         1,
         4,
         2
        ]
       },
       "count": 2
      },
      "count": 3
     },
     "no": {
      "target": 3,
      "budget": 2,
      "yes": {
       "target": 4,
       "budget": 1,
       "yes": {
        "profile": [
         3,
         2,
         2,
         1
        ]
       },
       "no": {
        "profile": [
         3,
         2,
         2,
         2
        ]
       },
       "count": 2
      },
      "no": {
       "target": 3,
       "budget": 3,
       "yes": {
        "profile": [
         3,
         2,
         3,
         2
        ]
       },
       "no": {
        "profile": [
         3,
         2,
         4,
         2
        ]
       },
       "count": 2
      },
      "count": 4
     },
     "count": 7
    },
    "no": {
     "target": 2,
     "budget": 3,
     "yes": {
      "target": 3,
      "budget": 2,
      "yes": {
       "target": 4,
       "budget": 1,
       "yes": {
        "profile": [
         3,
         3,
         2,
         1
        ]
       },
       "no": {
        "profile": [
         3,
         3,
         2,
         2
        ]
       },
       "count": 2
      },
      "no": {
       "target": 3,
       "budget": 3,
       "yes": {
        "profile": [
         3,
         3,
         3,
         2
        ]
       },
       "no": {
        "profile": [
         3,
         3,
         4,
         2
        ]
       },
       "count": 2
      },
      "count": 4
     },
     "no": {
      "target": 2,
      "budget": 4,
      "yes": {
       "profile": [
        3,
        4,
        2,
        2
       ]
      },
      "no": {
       "target": 2,
       "budget": 5,
       "yes": {
        "profile": [
         3,
         5,
         3,
         2
        ]
       },
       "no": {
        "profile": [
         3,
         6,
         4,
         2
        ]
       },
       "count": 2
      },
      "count": 3
     },
     "count": 7
    },
    "count": 14
   },
   "no": {
    "target": 4,
    "budget": 3,
    "yes": {
     "target": 2,
     "budget": 2,
     "yes": {
      "target": 3,
      "budget": 2,
      "yes": {
       "profile": [
        3,
        2,
        2,
        3
       ]
      },
      "no": {
       "target": 3,
       "budget": 3,
       "yes": {
        "profile": [
         3,
         2,
         3,
         3
        ]
       },
       "no": {
        "profile": [
         3,
         2,
         5,
         3
        ]
       },
       "count": 2
      },
      "count": 3
     },
     "no": {
      "target": 2,
      "budget": 3,
      "yes": {
       "target": 3,
       "budget": 2,
       "yes": {
        "profile": [
         3,
         3,
         2,
         3
        ]
       },
       "no": {
        "target": 3,
        "budget": 3,
        "yes": {
         "profile": [
          3,
          3,
          3,
          3
         ]
        },
        "no": {
         "profile": [
          3,
          3,
          6,
          3
         ]
        },
        "count": 2
       },
       "count": 3
      },
      "no": {
       "target": 2,
       "budget": 5,
       "yes": {
        "profile": [
         3,
         5,
         2,
         3
        ]
       },
       "no": {
        "target": 3,
        "budget": 3,
        "yes": {
         "profile": [
          3,
          6,
          3,
          3
         ]
        },
        "no": {
         "profile": [
          3,
          6,
          6,
          3
         ]
        },
        "count": 2
       },
       "count": 3
      },
      "count": 6
     },
     "count": 9
    },
    "no": {
     "target": 4,
     "budget": 5,
     "yes": {
      "target": 2,
      "budget": 2,
      "yes": {
       "target": 3,
       "budget": 2,
       "yes": {
        "profile": [
         3,
         2,
         2,
         4
        ]
       },
       "no": {
        "target": 3,
        "budget": 3,
        "yes": {
         "profile": [
          3,
          2,
          3,
          4
         ]
        },
        "no": {
         "profile": [
          3,
          2,
          5,
          4
         ]
        },
        "count": 2
       },
       "count": 3
      },
      "no": {
       "target": 2,
       "budget": 3,
       "yes": {
        "profile": [
         3,
         3,
         2,
         5
        ]
       },
       "no": {
        "profile": [
         3,
         6,
         2,
         5
        ]
       },
       "count": 2
      },
      "count": 5
     },
     "no": {
      "target": 2,
      "budget": 3,
      "yes": {
       "target": 3,
       "budget": 3,
       "yes": {
        "profile": [
         3,
         3,
         3,
         6
        ]
       },
       "no": {
        "profile": [
         3,
         3,
         6,
         6
        ]
       },
       "count": 2
      },
      "no": {
       "target": 3,
       "budget": 3,
       "yes": {
        "profile": [
         3,
         6,
         3,
         6
        ]
       },
       "no": {
        "profile": [
         3,
         6,
         9,
         12
        ]
       },
       "count": 2
      },
      "count": 4
     },
     "count": 9
    },
    "count": 18
   },
   "count": 32
  },
  "no": {
   "target": 1,
   "budget": 4,
   "yes": {
    "target": 4,
    "budget": 2,
    "yes": {
     "target": 2,
     "budget": 2,
     "yes": {
      "target": 3,
      "budget": 2,
      "yes": {
       "profile": [
        4,
        2,
        2,
        2
       ]
      },
      "no": {
       "target": 3,
       "budget": 3,
       "yes": {
        "profile": [
         4,
         2,
         3,
         2
        ]
       },
       "no": {
        "profile": [
         4,
         2,
         4,
         2
        ]
       },
       "count": 2
      },
      "count": 3
     },
     "no": {
      "target": 2,
      "budget": 3,
      "yes": {
       "target": 4,
       "budget": 1,
       "yes": {
        "profile": [
         4,
         3,
         2,
         1
        ]
       },
       "no": {
        "profile": [
         4,
         3,
         2,
         2
        ]
       },
       "count": 2
      },
      "no": {
       "profile": [
        4,
        4,
        2,
        2
       ]
      },
      "count": 3
     },
     "count": 6
    },
    "no": {
     "target": 4,
     "budget": 3,
     "yes": {
      "target": 2,
      "budget": 2,
      "yes": {
       "profile": [
        4,
        2,
        2,
        3
       ]
      },
      "no": {
       "target": 2,
       "budget": 3,
       "yes": {
        "profile": [
         4,
         3,
         2,
         3
        ]
       },
       "no": {
        "profile": [
         4,
         5,
         2,
         3
        ]
       },
       "count": 2
      },
      "count": 3
     },
     "no": {
      "target": 2,
      "budget": 2,
      "yes": {
       "profile": [
        4,
        2,
        2,
        4
       ]
      },
      "no": {
       "target": 2,
       "budget": 3,
       "yes": {
        "profile": [
         4,
         3,
         2,
         6
        ]
       },
       "no": {
        "profile": [
         4,
         8,
         2,
         6
        ]
       },
       "count": 2
      },
      "count": 3
     },
     "count": 6
    },
    "count": 12
   },
   "no": {
    "target": 3,
    "budget": 3,
    "yes": {
     "target": 2,
     "budget": 3,
     "yes": {
      "target": 1,
      "budget": 5,
      "yes": {
       "target": 2,
       "budget": 2,
       "yes": {
        "profile": [
         5,
         2,
         3,
         3
        ]
       },
       "no": {
        "profile": [
         5,
         3,
         3,
         2
        ]
       },
       "count": 2
      },
      "no": {
       "target": 2,
       "budget": 2,
       "yes": {
        "profile": [
         6,
         2,
         3,
         4
        ]
       },
       "no": {
        "target": 4,
        "budget": 3,
        "yes": {
         "profile": [
          6,
          3,
          3,
          3
         ]
        },
        "no": {
         "profile": [
          6,
          3,
          3,
          6
         ]
        },
        "count": 2
       },
       "count": 3
      },
      "count": 5
     },
     "no": {
      "target": 2,
      "budget": 5,
      "yes": {
       "profile": [
        6,
        5,
        3,
        2
       ]
      },
      "no": {
       "target": 2,
       "budget": 6,
       "yes": {
        "profile": [
         6,
         6,
         3,
         3
        ]
       },
       "no": {
        "profile": [
         6,
         12,
         3,
         9
        ]
       },
       "count": 2
      },
      "count": 3
     },
     "count": 8
    },
    "no": {
     "target": 1,
     "budget": 6,
     "yes": {
      "target": 1,
      "budget": 5,
      "yes": {
       "target": 2,
       "budget": 2,
       "yes": {
        "profile": [
         5,
         2,
         6,
         3
        ]
       },
       "no": {
        "profile": [
         5,
         3,
         4,
         2
        ]
       },
       "count": 2
      },
      "no": {
       "target": 2,
       "budget": 2,
       "yes": {
        "profile": [
         6,
         2,
         8,
         4
        ]
       },
       "no": {
        "profile": [
         6,
         3,
         6,
         3
        ]
       },
       "count": 2
      },
      "count": 4
     },
     "no": {
      "target": 1,
      "budget": 8,
      "yes": {
       "profile": [
        8,
        6,
        4,
        2
       ]
      },
      "no": {
       "target": 1,
       "budget": 9,
       "yes": {
        "profile": [
         9,
         3,
         12,
         6
        ]
       },
       "no": {
        "profile": [
         12,
         9,
         6,
         3
        ]
       },
       "count": 2
      },
      "count": 3
     },
     "count": 7
    },
    "count": 15
   },
   "count": 27
  },
  "count": 59
 },
 "count": 111
}
```
