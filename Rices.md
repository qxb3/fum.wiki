## [danielwerg](https://github.com/danielwerg)

<img src="https://private-user-images.githubusercontent.com/35052399/408902387-345e8b90-ebd4-4c8b-88fa-bdeae6353631.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3Mzg1NzY5NjEsIm5iZiI6MTczODU3NjY2MSwicGF0aCI6Ii8zNTA1MjM5OS80MDg5MDIzODctMzQ1ZThiOTAtZWJkNC00YzhiLTg4ZmEtYmRlYWU2MzUzNjMxLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAyMDMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMjAzVDA5NTc0MVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWNjZmExNGQxNWI4Mjc5MGExMjRmMDIyNWVhZTQ5Y2NhODhlZTcxNWY5MGZjYzlhNzk1Yjc4NGQ0OWFiM2U0YjAmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.0UtjN1D9stBUagKv2kq7HO35xiKH8ObHeti6NMfuQYo" />

<details>
  <summary>
    <h3>Layout Config</h3>
  </summary>

  ```json
  {
    "players": ["lowfi"],
    "debug": false,
    "keybinds": {
      "s": "next()",
      "p": "play_pause()",
      "-": "volume(-5)",
      "+": "volume(+5)",
      "q": "quit()"
    },
    "width": 40,
    "height": 2,
    "layout": [
      {
        "type": "container",
        "direction": "vertical",
        "children": [
          { "type": "label", "text": "$title" },
          {
            "type": "container",
            "children": [
              {
                "type": "container",
                "width": 3,
                "children": [
                  {
                    "type": "button",
                    "text": "$status_icon",
                    "action": "play_pause()"
                  },
                  { "type": "empty", "size": 1 },
                  { "type": "button", "text": "󰒭", "action": "next()" }
                ]
              },
              { "type": "empty", "size": 1 },
              {
                "type": "container",
                "children": [
                  { "type": "button", "text": "[" },
                  {
                    "type": "progress",
                    "progress": { "char": "/" },
                    "empty": { "char": " " }
                  },
                  { "type": "button", "text": "]" }
                ]
              },
              { "type": "empty", "size": 1 },
              {
                "type": "container",
                "width": 10,
                "children": [
                  { "type": "button", "text": "$position" },
                  { "type": "button", "text": "/" },
                  {
                    "type": "button",
                    "text": "var($length-style, $length)",
                    "action": "toggle($length-style, $length, $remaining-length)"
                  }
                ]
              }
            ]
          }
        ]
      }
    ]
  }
  ```
</details>

## [qxb3](https://github.com/qxb3)

<img width="400" height="220" src="https://raw.githubusercontent.com/qxb3/fum/refs/heads/main/repo/preconfig_02.png" />

<details>
  <summary>
    <h3>Layout Config</h3>
  </summary>

  ```json
  {
    "players": ["spotify"],
    "debug": false,
    "keybinds": {
      "esc;q": "quit()",
      "h": "prev()",
      "l": "next()",
      " ": "play_pause()",
      "-": "volume(-5)",
      "+": "volume(+5)",
      "left": "backward(2500)",
      "right": "forward(2500)"
    },
    "width": 40,
    "height": 7,
    "direction": "horizontal",
    "layout": [
      { "type": "cover-art", "width": 20 },
      { "type": "empty", "size": 2 },
      {
        "type": "container",
        "direction": "vertical",
        "children": [
          { "type": "label", "text": "󰝚 $title" },
          { "type": "label", "text": "󰠃 $artists" },
          { "type": "label", "text": "󰓎 get_meta(xesam:autoRating)" },
          { "type": "label", "text": " get_meta(xesam:discNumber)" },
          { "type": "container", "children": [] },
          {
            "type": "container",
            "height": 1,
            "children": [
              { "type": "button", "text": "󰒮", "action": "prev()" },
              { "type": "empty", "size": 3 },
              { "type": "button", "text": "$status_icon", "action": "play_pause()" },
              { "type": "empty", "size": 3 },
              { "type": "button", "text": "󰒭", "action": "next()" }
            ]
          },
          { "type": "progress", "progress": { "char": "" }, "empty": { "char": "-" } }
        ]
      }
    ]
  }
  ```
</details>

## [qxb3](https://github.com/qxb3)

<img width="220" height="220" src="https://raw.githubusercontent.com/qxb3/fum/refs/heads/main/repo/preconfig_01.png" />

<details>
  <summary>
    <h3>Layout Config</h3>
  </summary>

  ```json
  {
    "players": ["spotify"],
    "debug": false,
    "keybinds": {
      "esc;q": "quit()",
      "h": "prev()",
      "l": "next()",
      " ": "play_pause()",
      "-": "volume(-5)",
      "+": "volume(+5)",
      "left": "backward(2500)",
      "right": "forward(2500)"
    },
    "width": 22,
    "height": 10,
    "layout": [
      {
        "type": "container",
        "direction": "horizontal",
        "children": [
          {
            "type": "container",
            "direction": "vertical",
            "width": 20,
            "children": [
              { "type": "label", "text": "$title" },
              { "type": "cover-art" },
              { "type": "progress", "progress": { "char": "󰝤" }, "empty": { "char": "󰁱" } }
            ]
          },
          { "type": "empty", "size": 1 },
          {
            "type": "container",
            "direction": "vertical",
            "children": [
              { "type": "empty", "size": 1 },
              { "type": "button", "text": "󰒮", "action": "prev()" },
              { "type": "empty", "size": 1 },
              { "type": "button", "text": "$status_icon", "action": "play_pause()" },
              { "type": "empty", "size": 1 },
              { "type": "button", "text": "󰒭", "action": "next()" }
            ]
          }
        ]
      }
    ]
  }
  ```
</details>

## [qxb3](https://github.com/qxb3)

<img width="281" height="451" src="https://raw.githubusercontent.com/qxb3/fum/refs/heads/main/repo/preconfig_03.png" />

<details>
  <summary>
    <h3>Layout Config</h3>
  </summary>

  ```json
  {
    "players": ["spotify"],
    "debug": false,
    "keybinds": {
      "esc;q": "quit()",
      "h": "prev()",
      "l": "next()",
      " ": "play_pause()",
      "-": "volume(-5)",
      "+": "volume(+5)",
      "left": "backward(2500)",
      "right": "forward(2500)"
    },
    "width": 21,
    "height": 15,
    "direction": "vertical",
    "layout": [
      { "type": "label", "text": "> $title <", "align": "center" },
      { "type": "label", "text": "> $artists <", "align": "center" },
      { "type": "empty", "size": 1 },
      { "type": "cover-art" },
      { "type": "empty", "size": 1 },
      {
        "type": "container",
        "height": 1,
        "flex": "space-around",
        "children": [
          { "type": "button", "text": "󰒝", "action": "shuffle_toggle()" },
          { "type": "button", "text": "󰒮", "action": "prev()" },
          { "type": "button", "text": "$status_icon", "action": "play_pause()" },
          { "type": "button", "text": "󰒭", "action": "next()" },
          { "type": "button", "text": "󰑐", "action": "loop_track()" }
        ]
      },
      { "type": "empty", "size": 1 },
      { "type": "progress", "progress": { "char": ">" }, "empty": { "char": "<" } }
    ]
  }
  ```
</details>