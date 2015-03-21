# Format

```javascript
{

}
```


# Examples
======================================
![True](http://i.imgur.com/DX9gUW0.png)

```javascript
{
  "foodchain":[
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
      "foodchain":[
        {
          "type": "egg",
          "id": 4,
          "colorId": 1
        }
      ]
    }
  ]
}
  
```

======================================

![False](http://imgur.com/zPtz4y6.png)

```javascript
{
  "foodchain":[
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
      "foodchain":[
        {
          "type": "egg",
          "id": 4,
          "colorId": 2
        }
      ]
    }
  ]
}
```

==========================================================

![NOT](http://imgur.com/oyPkzZx.png)