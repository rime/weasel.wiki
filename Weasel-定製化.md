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
# style 選項
# refer：<https://github.com/rime/weasel/blob/master/RimeWithWeasel/RimeWithWeasel.cpp>
# Update at：2023.06.15
# Weasel 版本：15.0 
# Commit: 15f94f76967
style:
  # 字體設定
  # 字體1[:起始碼位:結束碼位:字重:字形][,字體2 ...]，例如：
  # "Segoe UI Emoji:20:39:bold:italic, Noto Color Emoji SVG:80, Arial:600:6ff, Segoe UI Emoji:80, LXGW Wenkai Narrow"
  # 字體會依次 fallback
  font_face: "Segoe UI Emoji:1f600, Microsoft YaHei" # 默認字體。為了保證部分 emoji 能正常顯示，建議將 emoji 字體放在首位，並指定起始碼位防止影響其他字符。refer <https://github.com/rime/weasel/issues/932>
  label_font_face: "Microsoft YaHei" # 標籤字體
  comment_font_face: "Microsoft YaHei" # 註釋字體
  font_point: 14 # 默認字體大小
  label_font_point: 14 # 標籤字體大小，不設定 fallback 到 font_point
  comment_font_point: 14 # 註釋字體大小，不設定 fallback 到 font_point

  inline_preedit: false # 行內顯示預編輯區：true；false
  preedit_type: composition # 預編輯區內容：composition（編碼）； preview（高亮候選）；preview_all（全部候選）

  # 佈局設定，同樣可以在 layout 的 type 下指定
  fullscreen: false # 全屏排列：true；false
  horizontal: false # 橫向排列：true；false
  vertical_text: false # 豎直排列：true；false
  vertical_text_left_to_right: false # 豎直排列下從左到右：true；false
  vertical_text_with_wrap: false # 豎直排列下，自動換行：true；false
  vertical_auto_reverse: false # 豎直佈局下，輸入窗口在上方時倒序排列：true；false

  label_format: "%s." # 標籤字符：%s. 效果為 1. 2. 3. ....
  mark_text: "" # 高亮字符，顯示在選中的候選標籤前
  ascii_tip_follow_cursor: false # 切換 ASCII 模式時，圖標跟隨光標
  enhanced_position: false # 無法定位候選框時，在窗口窗口左上角顯示候選框：true；false
  display_tray_icon: false # 托盤顯示獨立於語言欄的額外圖標：true；false
  antialias_mode: default # 次像素反鋸齒設定：default；force_dword；cleartype；grayscale；aliased

  layout:
    align_type: center # 對齊：top ; center ; bottom
    max_height: 0 # 候選框最大高度
    max_width: 0 # 候選框最大寬度，超過會摺疊
    min_height: 0 # 最小高度
    min_width: 160
    type: horizontal # horizontal（橫向）；vertical（豎直） ; vertical_text（文本豎直） ; vertical+fullscreen（豎向全屏） ; horizontal+fullscreen（橫向全拼）
    border_width: 3 # 邊框寬度，又名 border
    margin_x: 12 # 元素偏離候選邊框 X 軸距離；為負值時，不顯示候選框
    margin_y: 12 # 元素偏離候選邊框 Y 軸距離；為負值時，不顯示候選框
    spacing: 10 # 默認間隙
    candidate_spacing: 5 # 候選項之間的間隔
    hilite_spacing: 4 # 候選和標籤的間隔
    hilite_padding: 2 # 高亮區域和邊框的間隔。當值 ≥ margin 的值時，高亮顏色會覆蓋整個選中的候選區域，實現「天圓地方」的效果。參考文件末的配置
    shadow_offset_x: 4 # 陰影偏離和圓角大小
    shadow_offset_y: 4
    shadow_radius: 0
    corner_radius: 4 # 候選框圓角
    round_corner: 4  # 高亮區域圓角；又名 hilited_corner_radius


# 全部 color_schemes 選項，點擊小狼毫「輸入法設定」可以預覽皮膚效果
# 在小狼毫用户目錄新建 preview 文件夾，將自定義皮膚的截圖重命名為 color_scheme_<name>.png 放入此文件夾，可以在「輸入法設定」中看到自定義皮膚效果

preset_color_schemes:
  scheme_name: # 需要在 `style/color_schema` 指定的值
    name: # 方案設置中顯示的配色名稱
    author:
    color_format: # 顏色格式：argb；rgba
    # 默認
    back_color: # 背景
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


# 為特定的應用單獨設定選項
app_options:
  appname.exe: # 帶 .exe 的進程名，全小寫
    ascii_mode: true # 英文模式
  appname2.exe:
    ascii_mode: false # 非英文模式
```
