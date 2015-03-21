# Format

```javascript
foodChain = [
  family1, family2 ...  
]

family = {
  "id": int,
  "gators":[
    gator1 , gator2 ....
  ],
  "foodChain":[
    egg1, family1, egg2, family2...  
  ]
}

gator = {
  "id": int,
  "colorId": int,
}

egg = {
  "id": int,
  "colorId": int,
}
```


# Examples
======================================
![True](http://i.imgur.com/DX9gUW0.png)

```javascript
[
  {
    "type": "family",
    "id": 1,
    "gators": [
      {
        "type": "gator",
        "id": 2,
        "colorId": 1
      },
      {
        "type": "gator",
        "id": 3,
        "colorId": 2
      }
    ],
    "foodChain": [
      {
        "type": "egg",
        "id": 4,
        "colorId": 1
      }
    ]
  }
]
  
```

======================================

![False](http://imgur.com/zPtz4y6.png)
```javascript
[
  {
    "type": "family",
    "id": 1,
    "gators":[
      {
        "type": "gator",
        "id": 2,
        "colorId": 1
      },
      {
        "type": "gator",
        "id": 3,
        "colorId": 2
      }
    ],
    "foodChain":[
      {
        "type": "egg",
        "id": 4,
        "colorId": 2
      }
    ]
  }
]
```

==========================================================

![NOT](http://imgur.com/oyPkzZx.png)
_note:first question mark egg is red, second is green_
```javascript
[
  {
    "type": "family",
    "id": 1,
    "gators": [
      {
        "type": "gator",
        "id": 2,
        "colorId": 1
      }
    ],
    "foodChain": [
      {
        "type": "egg",
        "id": 3,
        "colorId": 1
      },
      {
        "type": "family",
        "id": 4,
        "gators": [
          {
            "type": "gator",
            "id": 6,
            "colorId": 2
          },
          {
            "type": "gator",
            "id": 7,
            "colorId": 3
          }
        ],
        "foodChain": [
          {
            "type": "egg",
            "id": 8,
            "colorId": 3
          }
        ]
      },
      {
        "type": "family",
        "id": 5,
        "gators": [
          {
            "type": "gator",
            "id": 9,
            "colorId": 4
          },
          {
            "type": "gator",
            "id": 10,
            "colorId": 5
          }
        ],
        "foodChain": [
          {
            "type": "egg",
            "id": 11,
            "colorId": 4
          }
        ]
      }
    ]
  }
]
```

==========================================================

![AND]
_note:first question mark egg is red, second is green_
```javascript
[
  {
    "type": "family",
    "id": 1,
    "gators": [
      {
        "type": "gator",
        "id": 2,
        "colorId": 1
      },
      {
        "type": "gator",
        "id": 3,
        "colorId": 2
      }
    ],
    "foodChain": [
      {
        "type": "egg",
        "id": 4,
        "colorId": 1
      },
      {
        "type": "egg",
        "id": 5,
        "colorId": 2
      },
      {
        "type": "family",
        "id": 6,
        "gators": [
          {
            "type": "gator",
            "id": 7,
            "colorId": 3
          },
          {
            "type": "gator",
            "id": 8,
            "colorId": 4
          }
        ],
        "foodChain": [
          {
            "type": "egg",
            "id": 9,
            "colorId": 4
          }
        ]
      }
    ]
  }
]
```