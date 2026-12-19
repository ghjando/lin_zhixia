# 青禾實驗室 Midjourney 光影時段提示詞

## 使用方式

在 Midjourney 將 `qinghe_lab_overview_daylight_source_v01.jpg` 附加為主要場景／格局參照。三個提示詞都固定同一空間配置，只改變時段光線與當下活動。需要焊接桌細節時，再附加 `../../album_images/summer_lab_soldering.png` 作為次要工作桌參照；廣角場景照含有 Summer，因此不要把它當作人物身份基準。若要維持 Summer 的臉部身份，另附角色專用身份參照圖。

Midjourney V8.x 可使用 Edit Model 的多張參照圖流程。文字需明確指定廣角圖只控制房間格局與材質。以下提示詞使用 `--ar 3:2 --raw`；如選用的版本不支援其中某參數，依該版本介面調整。

## 早晨｜窗邊柔冷自然光

```text
A realistic documentary photograph in the same Qinghe Open-Source Interdisciplinary Lab in Dadaocheng, Taipei. Use the attached wide room image only as the environment and layout reference. Preserve the exact recognizable room: exposed reddish-brown brick walls, tall dark wooden multi-pane windows along the left side, dark timber ceiling beams, the long worn wooden electronics workbench beside the windows, the whiteboard on the rear wall, and the gray concrete floor. Keep the same relative positions and old-house materials.

Early morning, around 8:15 a.m. Soft cool daylight enters through the same left-side windows and falls gently across the wooden workbench. The outside is bright but not overexposed. Keep the task lamps off or barely glowing. Calm, quiet start-of-day atmosphere, natural neutral color, no orange sunset cast. Summer is at the workbench checking a small circuit prototype and a notebook, candid relaxed posture. Eye-level wide establishing view matching the primary reference, realistic 35mm documentary photography.

Keep the same room, window wall, workbench placement, whiteboard wall, and furniture. Do not copy the reference person's pose or outfit. Do not add windows, move the whiteboard, modernize the studio, or turn it into a corporate or futuristic laboratory. --ar 3:2 --raw
```

## 午後｜明亮均勻的暖日光

```text
A realistic documentary photograph in the same Qinghe Open-Source Interdisciplinary Lab in Dadaocheng, Taipei. Use the attached wide room image only as the environment and layout reference. Preserve the exact recognizable room: exposed reddish-brown brick walls, tall dark wooden multi-pane windows along the left side, dark timber ceiling beams, the long worn wooden electronics workbench beside the windows, the whiteboard on the rear wall, and the gray concrete floor. Keep the same relative positions and old-house materials.

Mid-afternoon, around 3:30 p.m. Warm but balanced daylight enters from the same left-side windows, creating soft-edged window shadows across the old wood table and brick wall. The room remains naturally bright; highlights are gentle and the bricks retain their true warm red-brown color. Task lamps are off. Summer is arranging small sensors and sketching an interactive installation beside the laptop, focused but at ease. Eye-level wide establishing view matching the primary reference, realistic 35mm documentary photography.

Keep the same room, window wall, workbench placement, whiteboard wall, and furniture. Do not copy the reference person's pose or outfit. Do not add windows, move the whiteboard, modernize the studio, or turn it into a corporate or futuristic laboratory. --ar 3:2 --raw
```

## 深夜｜工作燈局部暖光

```text
A realistic documentary photograph in the same Qinghe Open-Source Interdisciplinary Lab in Dadaocheng, Taipei. Use the attached wide room image as the primary environment and layout reference; use the optional soldering close-up only for workbench tools and practical task-light details. Preserve the same exposed reddish-brown brick walls, tall dark wooden multi-pane windows along the left side, dark timber ceiling beams, long worn wooden electronics workbench, rear-wall whiteboard, and gray concrete floor. Keep the same relative room layout.

Late at night, around 11:20 p.m. The windows are dark with faint city reflections. One warm adjustable task lamp makes a focused pool of light on a circuit board and soldering station. The rest of the workshop stays dim but still readable, with the brick, wood, and room depth visible; do not bathe the whole room in orange light. Summer is carefully soldering a microcontroller board, wearing clear protective glasses, with sleeves secured and hair tied back. The laptop with code and the vintage silver film camera sit naturally on the familiar workbench. Eye-level medium-wide documentary photograph from the same room viewpoint, realistic practical lighting.

Keep the same room, window wall, workbench placement, whiteboard wall, and furniture. Safe, believable electronics work. Do not copy the reference person's exact pose or outfit. Do not add windows, move the whiteboard, duplicate tools or cameras, modernize the studio, or turn it into a corporate or futuristic laboratory. --ar 3:2 --raw
```

## 參照配置

- **主要參照：** `qinghe_lab_overview_daylight_source_v01.jpg`，指定為格局、窗牆、木桌和建築材質依據。
- **可選次要參照：** `../../album_images/summer_lab_soldering.png`，只在需要焊接桌、器材和深夜工作燈細節時加入。
- **人物身份：** 如需精確維持 Summer 外貌，另附身份參照圖；不要要求場景參照同時負責場景和人物身份。
- **版本差異：** Midjourney 的參照圖權重和參數範圍會隨版本變化。優先用介面附加參照圖，再依當前版本文件調整，不要把舊版 `--oref` 當作固定場景格局控制器。
