# 从区分时间到操作成本 · 计算记录

[返回实验](../README.md)

## results.json

<!-- hust-file {"name": "results.json", "sha256": "ccc68cd69f6ae82f981bb0f2f919679cce5496c9842cf21ab642c7db3f80e80d", "crlf": true, "end": true} -->

```json
{
  "S3": {
    "H": {
      "layers": {
        "0": {
          "blocks": 3,
          "bits": 1.584962501
        },
        "1": {
          "blocks": 3,
          "bits": 1.584962501
        },
        "2": {
          "blocks": 6,
          "bits": 2.584962501
        },
        "3": {
          "blocks": 6,
          "bits": 2.584962501
        },
        "4": {
          "blocks": 6,
          "bits": 2.584962501
        }
      },
      "tau_unordered": {
        "0": 12,
        "2": 3
      },
      "operations": {
        "(0, 1, 2)": {
          "C": 0,
          "lam": 0,
          "slack": 0,
          "upper": 0
        },
        "(0, 2, 1)": {
          "C": 3,
          "lam": 2,
          "slack": 1,
          "upper": "inf"
        },
        "(1, 0, 2)": {
          "C": 1,
          "lam": 0,
          "slack": 1,
          "upper": "inf"
        },
        "(1, 2, 0)": {
          "C": 2,
          "lam": 2,
          "slack": 0,
          "upper": "inf"
        },
        "(2, 0, 1)": {
          "C": 4,
          "lam": 2,
          "slack": 2,
          "upper": "inf"
        },
        "(2, 1, 0)": {
          "C": 3,
          "lam": 2,
          "slack": 1,
          "upper": "inf"
        }
      },
      "minimal_covers": [
        [
          [
            0,
            2,
            1
          ]
        ],
        [
          [
            1,
            2,
            0
          ]
        ],
        [
          [
            2,
            0,
            1
          ]
        ],
        [
          [
            2,
            1,
            0
          ]
        ]
      ],
      "fixed_generators": {
        "minimal_sets": [
          [
            [
              1,
              2,
              0
            ]
          ]
        ],
        "bounds": {
          "(0, 1, 2)": [
            0,
            0
          ],
          "(0, 2, 1)": [
            2,
            "inf"
          ],
          "(1, 0, 2)": [
            0,
            "inf"
          ],
          "(1, 2, 0)": [
            2,
            2
          ],
          "(2, 0, 1)": [
            2,
            4
          ],
          "(2, 1, 0)": [
            2,
            "inf"
          ]
        }
      },
      "normal": false,
      "ambiguous_products": 6
    },
    "A3": {
      "layers": {
        "0": {
          "blocks": 2,
          "bits": 1.0
        },
        "1": {
          "blocks": 2,
          "bits": 1.0
        },
        "2": {
          "blocks": 2,
          "bits": 1.0
        },
        "3": {
          "blocks": 2,
          "bits": 1.0
        },
        "4": {
          "blocks": 2,
          "bits": 1.0
        }
      },
      "tau_unordered": {
        "0": 9,
        "inf": 6
      },
      "operations": {
        "(0, 1, 2)": {
          "C": 0,
          "lam": 0,
          "slack": 0,
          "upper": 0
        },
        "(0, 2, 1)": {
          "C": 3,
          "lam": 0,
          "slack": 3,
          "upper": "inf"
        },
        "(1, 0, 2)": {
          "C": 1,
          "lam": 0,
          "slack": 1,
          "upper": "inf"
        },
        "(1, 2, 0)": {
          "C": 2,
          "lam": 0,
          "slack": 2,
          "upper": "inf"
        },
        "(2, 0, 1)": {
          "C": 4,
          "lam": 0,
          "slack": 4,
          "upper": "inf"
        },
        "(2, 1, 0)": {
          "C": 3,
          "lam": 0,
          "slack": 3,
          "upper": "inf"
        }
      },
      "minimal_covers": [
        []
      ],
      "fixed_generators": {
        "minimal_sets": [
          []
        ],
        "bounds": {
          "(0, 1, 2)": [
            0,
            0
          ],
          "(0, 2, 1)": [
            0,
            "inf"
          ],
          "(1, 0, 2)": [
            0,
            "inf"
          ],
          "(1, 2, 0)": [
            0,
            "inf"
          ],
          "(2, 0, 1)": [
            0,
            "inf"
          ],
          "(2, 1, 0)": [
            0,
            "inf"
          ]
        }
      },
      "normal": true,
      "ambiguous_products": 0,
      "quotient_table": [
        [
          0,
          1
        ],
        [
          1,
          0
        ]
      ]
    }
  },
  "C3": {
    "layers": {
      "0": {
        "blocks": 2,
        "bits": 0.918295834
      },
      "1": {
        "blocks": 3,
        "bits": 1.584962501
      },
      "2": {
        "blocks": 3,
        "bits": 1.584962501
      }
    },
    "tau_unordered": {
      "0": 2,
      "1": 1
    },
    "operations": {
      "0": {
        "C": 0,
        "lam": 0,
        "slack": 0,
        "upper": 0
      },
      "1": {
        "C": 1,
        "lam": 1,
        "slack": 0,
        "upper": 2
      },
      "2": {
        "C": 2,
        "lam": 1,
        "slack": 1,
        "upper": 2
      }
    },
    "minimal_covers": [
      [
        1
      ],
      [
        2
      ]
    ],
    "fixed_generators": {
      "minimal_sets": [
        [
          1
        ]
      ],
      "bounds": {
        "0": [
          0,
          0
        ],
        "1": [
          1,
          1
        ],
        "2": [
          2,
          2
        ]
      }
    }
  },
  "C4_jump": {
    "0": {
      "layers": {
        "0": {
          "blocks": 2,
          "bits": 0.811278124
        },
        "10": {
          "blocks": 4,
          "bits": 2.0
        }
      },
      "tau_unordered": {
        "0": 3,
        "10": 3
      },
      "operations": {
        "0": {
          "C": 0,
          "lam": 0,
          "slack": 0,
          "upper": 0
        },
        "1": {
          "C": 10,
          "lam": 10,
          "slack": 0,
          "upper": 20
        },
        "2": {
          "C": 10,
          "lam": 10,
          "slack": 0,
          "upper": 20
        },
        "3": {
          "C": 10,
          "lam": 10,
          "slack": 0,
          "upper": 20
        }
      },
      "minimal_covers": [
        [
          1,
          2
        ],
        [
          1,
          3
        ],
        [
          2,
          3
        ]
      ],
      "fixed_generators": {
        "minimal_sets": [
          [
            1,
            2
          ],
          [
            1,
            3
          ],
          [
            2,
            3
          ]
        ],
        "bounds": {
          "0": [
            0,
            0
          ],
          "1": [
            10,
            20
          ],
          "2": [
            10,
            20
          ],
          "3": [
            10,
            20
          ]
        }
      }
    },
    "1": {
      "layers": {
        "0": {
          "blocks": 2,
          "bits": 0.811278124
        },
        "10": {
          "blocks": 3,
          "bits": 1.5
        },
        "11": {
          "blocks": 4,
          "bits": 2.0
        }
      },
      "tau_unordered": {
        "0": 3,
        "11": 1,
        "10": 2
      },
      "operations": {
        "0": {
          "C": 0,
          "lam": 0,
          "slack": 0,
          "upper": 0
        },
        "1": {
          "C": 10,
          "lam": 10,
          "slack": 0,
          "upper": 10
        },
        "2": {
          "C": 11,
          "lam": 11,
          "slack": 0,
          "upper": 20
        },
        "3": {
          "C": 11,
          "lam": 11,
          "slack": 0,
          "upper": 21
        }
      },
      "minimal_covers": [
        [
          1,
          2
        ],
        [
          1,
          3
        ]
      ],
      "fixed_generators": {
        "minimal_sets": [
          [
            1,
            2
          ],
          [
            1,
            3
          ]
        ],
        "bounds": {
          "0": [
            0,
            0
          ],
          "1": [
            10,
            10
          ],
          "2": [
            11,
            20
          ],
          "3": [
            11,
            21
          ]
        }
      }
    }
  },
  "V4": {
    "marginal_bits": [
      1.0,
      1.0,
      1.0
    ],
    "pair_bits": [
      2.0,
      2.0,
      2.0
    ]
  },
  "Aff5": {
    "layers": {
      "0": {
        "blocks": 5,
        "bits": 2.321928095
      },
      "1": {
        "blocks": 20,
        "bits": 4.321928095
      },
      "2": {
        "blocks": 20,
        "bits": 4.321928095
      },
      "3": {
        "blocks": 20,
        "bits": 4.321928095
      },
      "4": {
        "blocks": 20,
        "bits": 4.321928095
      },
      "5": {
        "blocks": 20,
        "bits": 4.321928095
      },
      "6": {
        "blocks": 20,
        "bits": 4.321928095
      },
      "7": {
        "blocks": 20,
        "bits": 4.321928095
      }
    },
    "tau_unordered": {
      "0": 160,
      "1": 30
    },
    "operations": {
      "(1, 0)": {
        "C": 0,
        "lam": 0,
        "slack": 0
      },
      "(1, 1)": {
        "C": 1,
        "lam": 1,
        "slack": 0
      },
      "(1, 2)": {
        "C": 2,
        "lam": 1,
        "slack": 1
      },
      "(1, 3)": {
        "C": 3,
        "lam": 1,
        "slack": 2
      },
      "(1, 4)": {
        "C": 4,
        "lam": 1,
        "slack": 3
      },
      "(2, 0)": {
        "C": 2,
        "lam": 0,
        "slack": 2
      },
      "(2, 1)": {
        "C": 3,
        "lam": 1,
        "slack": 2
      },
      "(2, 2)": {
        "C": 3,
        "lam": 1,
        "slack": 2
      },
      "(2, 3)": {
        "C": 4,
        "lam": 1,
        "slack": 3
      },
      "(2, 4)": {
        "C": 4,
        "lam": 1,
        "slack": 3
      },
      "(3, 0)": {
        "C": 6,
        "lam": 0,
        "slack": 6
      },
      "(3, 1)": {
        "C": 7,
        "lam": 1,
        "slack": 6
      },
      "(3, 2)": {
        "C": 7,
        "lam": 1,
        "slack": 6
      },
      "(3, 3)": {
        "C": 7,
        "lam": 1,
        "slack": 6
      },
      "(3, 4)": {
        "C": 7,
        "lam": 1,
        "slack": 6
      },
      "(4, 0)": {
        "C": 4,
        "lam": 0,
        "slack": 4
      },
      "(4, 1)": {
        "C": 5,
        "lam": 1,
        "slack": 4
      },
      "(4, 2)": {
        "C": 5,
        "lam": 1,
        "slack": 4
      },
      "(4, 3)": {
        "C": 6,
        "lam": 1,
        "slack": 5
      },
      "(4, 4)": {
        "C": 5,
        "lam": 1,
        "slack": 4
      }
    },
    "total_slack": 69,
    "wrong_addition": 240
  },
  "derived": {
    "3": {
      "orders": [
        6,
        3,
        1
      ],
      "stationary": 1,
      "solvable": true
    },
    "4": {
      "orders": [
        24,
        12,
        4,
        1
      ],
      "stationary": 1,
      "solvable": true
    },
    "5": {
      "orders": [
        120,
        60
      ],
      "stationary": 60,
      "solvable": false
    }
  },
  "learning": {
    "worlds": 360,
    "ideals": 29,
    "path_count": 177,
    "frontier": [
      [
        16,
        13
      ],
      [
        17,
        11
      ],
      [
        18,
        10
      ],
      [
        19,
        8
      ]
    ],
    "kappa": 3.75,
    "outcomes": {
      "free": {
        "time": 16,
        "count": 7,
        "example": [
          "NQuRwF",
          16,
          13,
          2.0,
          0
        ]
      },
      "E11": {
        "time": 17,
        "count": 16,
        "example": [
          "INQURwF",
          17,
          11,
          1.584962501,
          0
        ]
      },
      "E10": {
        "time": 18,
        "count": 42,
        "example": [
          "GNQAuRF",
          18,
          10,
          2.0,
          0
        ]
      },
      "E8": {
        "time": 19,
        "count": 112,
        "example": [
          "GINQAURF",
          19,
          8,
          1.584962501,
          0
        ]
      },
      "M1": {
        "time": 19,
        "count": 31,
        "example": [
          "INQAGURF",
          19,
          8,
          1.0,
          0.222222222
        ]
      },
      "M1_V0.2": {
        "time": "inf",
        "count": 0
      },
      "V0.2": {
        "time": 16,
        "count": 7,
        "example": [
          "NQuRwF",
          16,
          13,
          2.0,
          0
        ]
      }
    },
    "initial_H": 3.906890596,
    "final_H": 8.491853096,
    "step_statistics": {
      " + N": [
        1.0,
        0.0
      ],
      " + I": [
        1.0,
        0.0
      ],
      " + u": [
        2.0,
        0.0
      ],
      " + G": [
        1.584962501,
        0.0
      ],
      "N + Q": [
        0.0,
        0.0
      ],
      "N + I": [
        1.0,
        0.0
      ],
      "N + u": [
        2.0,
        0.0
      ],
      "N + G": [
        1.584962501,
        0.0
      ],
      "I + N": [
        1.0,
        0.0
      ],
      "I + U": [
        1.0,
        0.0
      ],
      "I + G": [
        1.584962501,
        0.0
      ],
      "G + N": [
        1.0,
        0.0
      ],
      "G + I": [
        1.0,
        0.0
      ],
      "G + u": [
        2.0,
        0.0
      ],
      "NQ + I": [
        1.0,
        0.0
      ],
      "NQ + u": [
        2.0,
        0.0
      ],
      "NQ + A": [
        0.918295834,
        0.222222222
      ],
      "NQ + G": [
        1.584962501,
        0.0
      ],
      "NQ + w": [
        1.584962501,
        0.0
      ],
      "IN + Q": [
        0.0,
        0.0
      ],
      "IN + U": [
        1.0,
        0.0
      ],
      "IN + G": [
        1.584962501,
        0.0
      ],
      "GN + Q": [
        0.0,
        0.0
      ],
      "GN + I": [
        1.0,
        0.0
      ],
      "GN + u": [
        2.0,
        0.0
      ],
      "IU + N": [
        1.0,
        0.0
      ],
      "IU + G": [
        1.584962501,
        0.0
      ],
      "GI + N": [
        1.0,
        0.0
      ],
      "GI + U": [
        1.0,
        0.0
      ],
      "INQ + U": [
        1.0,
        0.0
      ],
      "INQ + A": [
        0.918295834,
        0.222222222
      ],
      "INQ + G": [
        1.584962501,
        0.0
      ],
      "INQ + w": [
        1.584962501,
        0.0
      ],
      "ANQ + I": [
        1.0,
        0.0
      ],
      "ANQ + u": [
        2.0,
        0.0
      ],
      "ANQ + G": [
        0.666666667,
        0.222222222
      ],
      "GNQ + I": [
        1.0,
        0.0
      ],
      "GNQ + u": [
        2.0,
        0.0
      ],
      "GNQ + A": [
        0.0,
        0.0
      ],
      "INU + Q": [
        0.0,
        0.0
      ],
      "INU + G": [
        1.584962501,
        0.0
      ],
      "GIN + Q": [
        0.0,
        0.0
      ],
      "GIN + U": [
        1.0,
        0.0
      ],
      "GIU + N": [
        1.0,
        0.0
      ],
      "INQU + R": [
        0.0,
        0.0
      ],
      "INQU + A": [
        0.918295834,
        0.222222222
      ],
      "INQU + G": [
        1.584962501,
        0.0
      ],
      "INQU + w": [
        1.584962501,
        0.0
      ],
      "AINQ + U": [
        1.0,
        0.0
      ],
      "AINQ + G": [
        0.666666667,
        0.222222222
      ],
      "GINQ + U": [
        1.0,
        0.0
      ],
      "GINQ + A": [
        0.0,
        0.0
      ],
      "AGNQ + I": [
        1.0,
        0.0
      ],
      "AGNQ + u": [
        2.0,
        0.0
      ],
      "GINU + Q": [
        0.0,
        0.0
      ],
      "INQRU + A": [
        0.918295834,
        0.222222222
      ],
      "INQRU + G": [
        1.584962501,
        0.0
      ],
      "INQRU + w": [
        1.584962501,
        0.0
      ],
      "AINQU + R": [
        0.0,
        0.0
      ],
      "AINQU + G": [
        0.666666667,
        0.222222222
      ],
      "GINQU + R": [
        0.0,
        0.0
      ],
      "GINQU + A": [
        0.0,
        0.0
      ],
      "AGINQ + U": [
        1.0,
        0.0
      ],
      "AINQRU + G": [
        0.666666667,
        0.222222222
      ],
      "GINQRU + A": [
        0.0,
        0.0
      ],
      "AGINQU + R": [
        0.0,
        0.0
      ],
      "AGINQRU + F": [
        0.0,
        0.0
      ]
    },
    "boundary": {
      "0": [
        1,
        1
      ],
      "1": [
        1,
        5
      ],
      "3": [
        3,
        19
      ],
      "5": [
        3,
        27
      ],
      "7": [
        6,
        29
      ],
      "10": [
        9,
        29
      ],
      "20": [
        19,
        29
      ],
      "40": [
        29,
        29
      ]
    }
  },
  "kernel_checks": 18225
}
```
