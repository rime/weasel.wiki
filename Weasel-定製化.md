若要定製 Weasel 的使用體驗（外觀、 Weasel 獨有的行為等），請於用户目錄新建 `weasel.custom.yaml` 。

Weasel 還有更多可以定製的行為，如下是一個完整的 Weasel 功能列表與其詳細説明。

## 樣式（style）

`style` 節點下的選項控制小狼毫的各種呈現效果，如候選框位置、圓角、字體、佈局等。

### 字體（font）

```yaml
# weasel.yaml
style:
  font_face: "Segoe UI Emoji:1f600, Microsoft YaHei"
  label_font_face: "Microsoft YaHei" 
  comment_font_face: "Microsoft YaHei"
  font_point: 14
  label_font_point: 14 
  comment_font_point: 14
```

| 選項                 | 值             | 説明     |
| -------------------- | -------------- | -------- |
| `font_face`          | 字體1,字體2... | 全局字體 |
| `label_font_face`    | 字體1,字體2... | 標籤字體 |
| `comment_font_face`  | 字體1,字體2... | 註釋字體 |
| `font_point`         | integer( `14`, `28` ...)       | 全局字號 |
| `abel_font_point`    | integer        | 標籤字號 |
| `comment_font_point` | integer        | 註釋字號 |

你可以分別指定全局字符，標籤字符和註釋字符的字體。每個字體條目都支持同時指定多個字體，字體間之間用逗號分隔。當某個字符用首位字體無法呈現時，會順位使用第二個指定的字體呈現，以此類推。指定字體的格式為：

`字體1[:起始碼位:結束碼位:字重:字形][,字體2 ...]`

例如：

```yaml
font_face: "Segoe UI Emoji:80, LXGW Wenkai Narrow"
```

以上代碼為全局字符設定了兩個字體：Segoe UI Emoji 和 LXGW Wenkai Narrow。譬如，小狼毫需要顯示字符 `😄`，該字符可以用第一個指定的字體 Segoe UI Emoji 顯示，因而 `😄` 便會使用該字體；當小狼毫需要顯示字符 `笑` 時，該字符不可以用字體 Segoe UI Emoji 顯示，小狼毫便會用 LXGW Wenkai Narrow 字體顯示該字符。又如：

```yaml
label_font_face: Segoe UI Emoji:20:39:bold:italic, Noto Color Emoji SVG:80, Arial:600:6ff
```

關於字體設定更加詳細的解釋，可以參看 Wiki 中的 [字體設定](字體設定) 頁面。

> 為了保證部分 emoji 能正常顯示，建議將 emoji 字體放在首位，並指定起始碼位防止影響其他字符。<https://github.com/rime/weasel/issues/932>

### 窗口

```yaml
# weasel.yaml
style:
  fullscreen: false 
  horizontal: false
  vertical_text: false
  vertical_text_left_to_right: false
  vertical_text_with_wrap: false
  vertical_auto_reverse: false
```

| 選項                          | 值                 | 説明                                 |
| ----------------------------- | ------------------ | ------------------------------------ |
| `fullscreen`                  | bool（`true`; `false`) | 是否全屏顯示窗口                   |
| `horizontal`                  | bool               | 是否橫向顯示窗口                   |
| `vertical_text`               | bool               | 豎排佈局                             |
| `vertical_text_left_to_right` | bool               | 從左到右豎排                    |
| `vertical_text_with_wrap` | bool               | 豎排自動換行                 |
| `vertical_text_left_to_right` | bool               | 豎排輸入窗口在上方時倒序排列 |

效果預覽：

`horizontal: false`

![image](https://github.com/rime/weasel/assets/76689045/58ff8d99-3c48-4910-9d1c-e1d0c339543a)

`horizontal: true`

![image](https://github.com/rime/weasel/assets/76689045/85f5034e-942b-43c1-9d74-26ab99db73ac)

`vertical_text: true`；`vertical_text_left_to_right: true`

![image](https://github.com/rime/weasel/assets/76689045/63864a8a-5b58-4f11-9dc0-6c1d7000ebca)

### 預編輯區（preedit）

```yaml
# weasel.yaml
style:
  inline_preedit: false # 行內顯示預編輯區：true；false
  preedit_type: composition # 預編輯區內容：composition（編碼）； preview（高亮候選）；preview_all（全部候選）
```

| 選項             | 值                                                           | 説明                   |
| ---------------- | ------------------------------------------------------------ | ---------------------- |
| `inline_preedit` | bool                                                         | 是否在行內顯示預編輯區 |
| `preedit_type`   | composition（編碼）； preview（高亮候選）；preview_all（全部候選） | 預編輯區顯示內容       |

效果預覽：

`inline_preedit: false`；`preedit_type: composition`（默認）

![image](https://github.com/rime/weasel/assets/76689045/47032dce-b90c-4797-9497-a88a593107c8)

`inline_preedit: false`；`preedit_type: preview`

![image](https://github.com/rime/weasel/assets/76689045/0918c171-68bb-469d-8d14-3f1ed0f019a0)

`inline_preedit: true`；`preedit_type: composition`

![image](https://github.com/rime/weasel/assets/76689045/cc2b14b5-ff43-4f33-82a4-497b58e77df8)

`inline_preedit: true`；`preedit_type: preview_all` ; `margin_x: -1`；`margin_y: -1`

![image](https://github.com/rime/weasel/assets/76689045/81732801-d634-4419-b8ef-d4650020ded8)

### 其他選項

```yaml
style:
  label_format: "%s."
  mark_text: ""
  ascii_tip_follow_cursor: false
  enhanced_position: false
  display_tray_icon: false
  antialias_mode: default
```

| 選項                      | 值                                                  | 説明                                        |
| ------------------------- | --------------------------------------------------- | ------------------------------------------- |
| `label_format`            | string                                              | 標籤字符，例如 `%s.` 的效果為 1. 2. 3. .... |
| `mark_text`               | string                                              | 高亮標記字符，顯示在選中的候選標籤前        |
| `ascii_tip_follow_cursor` | bool                                                | 切換 ASCII 模式時，提示圖標跟隨光標         |
| `enhanced_position`       | bool                                                | 無法定位候選框時，在窗口左上角顯示候選框    |
| `display_tray_icon`       | bool                                                | 託盤顯示獨立於語言欄的額外圖標              |
| `antialias_mode`          | default；force_dword；cleartype；grayscale；aliased | 次像素反鋸齒設定                            |

### 佈局（layout）

以下選項在 `style/layout:` 中：

```yaml
# weasel.yaml
style:
  layout:
    align_type: center
    max_height: 0
    max_width: 0
    min_height: 0
    min_width: 160
    type: horizontal
    border_width: 3
    margin_x: 12
    margin_y: 12
    spacing: 10
    candidate_spacing: 5
    hilite_spacing: 4
    hilite_padding: 2
    shadow_offset_x: 4
    shadow_offset_y: 4
    shadow_radius: 0
    corner_radius: 4
    round_corner: 4
```

| 選項                                  | 值                                                           | 説明                                           |
| ------------------------------------- | ------------------------------------------------------------ | ---------------------------------------------- |
| `align_type`                          | top ; center ; bottom                                        | 對齊規則                                       |
| `max_height` & `max_width`            | integer                                                      | 候選框最大高度、寬度。超過設定值會嘗試自動摺疊 |
| `min_height` & `min_width`            | integer                                                      | 候選框最小高度、寬度                           |
| `type`                                | `horizontal`（橫向）；`vertical`（豎直） ; `vertical_text`（文本豎直） ; `vertical+fullscreen`（豎向全屏） ; `horizontal+fullscreen`（橫向全拼） | 佈局類型；功能近似 style 下的窗口控制選項      |
| `border_width`                        | integer                                                      | 邊框寬度，別名 `border`                        |
| `margin_x` & `margin_y`               | integer                                                      | 元素偏離候選邊框 X 和 Y 軸的距離               |
| `spacing`                             | integer                                                      | 預編輯區域和候選區域的間隔                                      |
| `candidate_spacing`                   | integer                                                      | 候選項之間的間隔                               |
| `hilite_spacing`                      | integer                                                      | 候選和標籤的間隔                               |
| `hilite_padding`                      | integer                                                      | 高亮區域和邊框的間隔                           |
| `shadow_offset_x` & `shadow_offset_y` | integer                                                      | 陰影繪製的偏離距離                             |
| `shadow_radius`                       | integer                                                      | 陰影大小                                       |
| `corner_radius`                       | integer                                                      | 窗口圓角                                       |
| `round_corner`                        | integer                                                      | 高亮區域圓角，別名 `hilited_corner_radius`     |

當 `hilite_padding` 的值 ≥ `margin_x` 和 `margin_y` 的值時，高亮顏色會覆蓋整個選中的候選區域，呈現「天圓地方」的效果。

### 配色方案（color_schemes）

```yaml
style:
  color_schemes: <scheme_name>
```

在此處指定所用的配色方案名稱。你也可以使用小狼毫「輸入法設定」功能指定配色方案。

> 此處指定的是適用於所有方案的配色，其優先級低於在特定輸入方案中定義的 'style/color_schemes'。例如，在 `weasel.custom.yaml` 指定 `"style/color_schemes": google`；同時在 `98wubi.schema.custom.yaml` 中指定 `"style/color_schemes": youtube`。當使用其他方案時，配色為 google，當切換為 98wubi 輸入方案時，配色仍將會是 youtube。

## 預定義配色方案（preset_color_schemes）

```yaml
# weasel.yaml
preset_color_schemes:
  scheme_name:
    name: # 方案設置中顯示的配色名稱
    author:
    color_format: # 顏色格式：argb；rgba
    # 默認
    back_color: # 背景顏色
    border_color: # 邊框
    comment_text_color: # 註釋
    label_color: # 標籤
    shadow_color: # 陰影
    text_color: # 文字
    # 候選區域
    candidate_back_color:
    candidate_border_color:
    candidate_shadow_color:
    candidate_text_color:
    # 高亮區域
    hilited_back_color:
    hilited_comment_text_color:
    hilited_label_color:
    hilited_mark_color:
    hilited_shadow_color:
    hilited_text_color:
    # 高亮的候選區域
    hilited_candidate_back_color:
    hilited_candidate_border_color:
    hilited_candidate_shadow_color:
    hilited_candidate_text_color:
    # 翻頁
    nextpage_color:
    prevpage_color:

```

`preset_color_schemes` 節點下的 `scheme_name` 是該配色方案的真實名稱，用於配置文件中指定方案。`scheme_name` 節點下的 `name` 為該方案的顯示名稱，用在小狼毫「輸入法設定」界面中。

示例配色方案：

```yaml
# weasel.custom.yaml
patch:
    "preset_color_schemes/NordLight":
        author: Mirtle
        color_format: rgba
        back_color: 0xECEFF4
        border_color: 0xECEFF4
        candidate_back_color: 0xECEFF4
        candidate_text_color: 0x2E3440
        comment_text_color: 0xD08770
        hilited_back_color: 0xEBCB8B
        hilited_candidate_back_color: 0x8FBCBB
        hilited_candidate_text_color: 0x2E3440
        hilited_comment_text_color: 0xBF616A
        hilited_label_color: 0x2E3440c8
        hilited_mark_color: 0xBF616A
        hilited_text_color: 0x000000
        label_color: 0x2E3440b4
        name: "Nord 淺色/ Nord light"
        text_color: 0x2E3440
```

點擊小狼毫「輸入法設定」可以預覽各種配色方案效果。想要自定義的配色方案在「輸入法設定」中顯示，可以：

1. 在小狼毫用户目錄新建 preview 文件夾；
2. 為將自定義配色方案創建截圖，推薦尺寸為寬:高 = 155:216；
3. 將自定義皮膚的截圖重命名為 `color_scheme_<scheme_name>.png` 放入此文件夾。比如説，在上面的例子中我需要將截圖命名為 `color_scheme_NordLight.png`。

## 應用設置（app_options）

```yaml
# weasel.yaml
app_options:
  appname1.exe:
    ascii_mode: true # 英文模式
  appname2.exe:
    ascii_mode: false # 非英文模式
```

`app_options` 下子節點填入應用的小寫進程名，如 `notepad.exe`、`winword.exe`。以下配置設定打開任務管理器時，ASCII 模式打開，打開 Keypirinha 時，ASCII 模式關閉：

```yaml
# weasel.custom.yaml
patch:
  app_options:
    taskmgr.exe: {ascii_mode: true}
    keypirinha.exe: {ascii_mode: false}
```

## 示例

一個定製文件的例子如下：

```yaml
patch:
  style:
    display_tray_icon: false
    enhanced_position: false
    font_face: "微軟雅黑"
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
