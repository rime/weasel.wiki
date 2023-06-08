若要定製 Weasel 的使用體驗（外觀、 Weasel 獨有的行爲等），請於用戶目錄新建 `weasel.custom.yaml` 。

一個定製文件的例子如下：

```yaml
patch:
  style:
    display_tray_icon: false
    enhanced_position: false
    font_face: "微软雅黑"
    font_point: 14
    horizontal: true
    inline_preedit: true
    preedit_type: composition
    layout:
      min_width: 9
      min_height: 9
      border: 3
      border_width: 2
      margin_x: 5
      margin_y: 6
      spacing: 6
      candidate_spacing: 5
      hilite_spacing: 10
      hilite_padding: 2
      corner_radius: 10
      round_corner: 5
      shadow_radius: 5
      shadow_offset_x: 3
      shadow_offset_y: 3
    color_scheme: sdlight

  preset_color_schemes:
    sdlight:
      name: "Simple Design Light"
      text_color: 0x424242
      back_color: 0xFFFFFF
      border_color: 0x00FFFFFF
      shadow_color: 0xAA000000
      hilited_text_color: 0x999999
      hilited_back_color: 0xD75A22
      hilited_candidate_text_color: 0xFFFFFF
      hilited_candidate_back_color: 0xD75A22
```

Weasel 還有更多可以定製的行爲，如下是一個完整的 Weasel 功能列表與其說明：

```yaml
TODO:
  TODO:
```

詳細說明：
