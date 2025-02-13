## [danielwerg](https://github.com/danielwerg) - lowfi clone

<img src="https://private-user-images.githubusercontent.com/35052399/409093938-868143a5-9a84-45c8-acb4-6532b26640f9.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3Mzg3OTQyMjQsIm5iZiI6MTczODc5MzkyNCwicGF0aCI6Ii8zNTA1MjM5OS80MDkwOTM5MzgtODY4MTQzYTUtOWE4NC00NWM4LWFjYjQtNjUzMmIyNjY0MGY5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAyMDUlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMjA1VDIyMTg0NFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTFhMmM4NGMzZDdlMDQwYzUzZDMzNDUyY2YzYjQ4YmM1YWMzMDI2MzM0MDg5NTY1ZmRkZjFkYjZiYmUxYWRjMDEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.HMUq7d4SygBk2VeDqnuHE52B_EaMZ8X56BTV0D74w_s" />

<details>
  <summary>
    <h3>Layout Config</h3>
  </summary>

    Difference compared to lowfi UI

    * No border around
    * Instead of playing or paused there is play/pause and next button
    * toggle-able length/remaining length (had to set width for it, so might not work if tracks is 10 minutes or longer)
    * missing UI element to display volume change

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
                    "text": "$status-icon",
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
              { "type": "button", "text": "$status-icon", "action": "play_pause()" },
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
              { "type": "button", "text": "$status-icon", "action": "play_pause()" },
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
          { "type": "button", "text": "$status-icon", "action": "play_pause()" },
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

## [qxb3](https://github.com/qxb3)

<img src="https://raw.githubusercontent.com/qxb3/fum/refs/heads/main/repo/preconfig_04.png" />

<details>
  <summary>
    <h3>Layout Config</h3>
  </summary>

  ```json
  {
    "players": ["spotify", "mpv"],
    "use_active_player": true,
    "width": 30,
    "height": 5,
    "layout": [
      { "type": "label", "text": "$title", "align": "center", "bold": true },
      { "type": "label", "text": "$artists", "align": "center" },
      { "type": "empty", "size": 1 },
      {
        "type": "container",
        "flex": "space-between",
        "children": [
          { "type": "button", "text": "prev", "action": "prev()" },
          { "type": "button", "text": "play/pause", "action": "play_pause()" },
          { "type": "button", "text": "next", "action": "next()" }
        ]
      },
      { "type": "progress", "progress": { "char": "■", "fg": "white" }, "empty": { "char": "□", "fg": "gray" } }
    ]
  }
  ```
</details>

## [qxb3](https://github.com/qxb3)

<img src="https://raw.githubusercontent.com/qxb3/fum/refs/heads/main/repo/preconfig_05.png" />

<details>
  <summary>
    <h3>Layout Config</h3>
  </summary>

  ```json
  {
    "players": ["spotify"],
    "width": 40,
    "height": 14,
    "layout": [
      {
        "type": "container",
        "height": 3,
        "direction": "vertical",
        "children": [
          {
            "type": "label",
            "text": "==[ $title ]==",
            "align": "center",
            "bold": true,
            "fg": "yellow"
          },
          {
            "type": "progress",
            "progress": { "char": "=", "fg": "green" },
            "empty": { "char": "-", "fg": "gray" }
          }
        ]
      },
      { "type": "empty", "size": 1 },
      {
        "type": "container",
        "children": [
          { "type": "cover-art" },
          { "type": "button", "direction": "vertical", "text": "prev", "action": "prev()" },
          { "type": "empty", "size": 2 },
          { "type": "button", "direction": "vertical", "text": "$status-text", "action": "play_pause()" },
          { "type": "empty", "size": 2 },
          { "type": "button", "direction": "vertical", "text": "next", "action": "next()" }
        ]
      }
    ]
  }
  ```
</details>