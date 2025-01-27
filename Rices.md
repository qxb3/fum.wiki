## [qxb3](https://github.com/qxb3)

<img width="400" height="220" src="https://raw.githubusercontent.com/qxb3/fum/refs/heads/main/repo/preconfig_02.png" />

<details>
  <summary>
    <h3>Layout Config</h3>
  </summary>

  ```json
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
  ```
</details>

## [qxb3](https://github.com/qxb3)

<img width="220" height="220" src="https://raw.githubusercontent.com/qxb3/fum/refs/heads/main/repo/preconfig_01.png" />

<details>
  <summary>
    <h3>Layout Config</h3>
  </summary>

  ```json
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
  ```
</details>

## [qxb3](https://github.com/qxb3)

<img width="281" height="451" src="https://raw.githubusercontent.com/qxb3/fum/refs/heads/main/repo/preconfig_03.png" />

<details>
  <summary>
    <h3>Layout Config</h3>
  </summary>

  ```json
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
  ```
</details>