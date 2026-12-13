# 夜雨行 · 偃灯镇

[开始游戏](https://506218109-oss.github.io/yeyu-game/)　·　电脑浏览器与键盘

雨夜封镇，长明台却还在唱戏。扮演沈翎，从听潮渡穿过织灯巷、照壁前，走上戏台，斩断最后一根傀线。

## 键位

| 按键 | 操作 |
| --- | --- |
| Enter / H | 开始、继续 / 查看招式谱 |
| A D 或左右方向键 | 移动。清场后按住 D 走向右侧 |
| 空格 / Shift / U | 跳跃 / 闪避 / 格挡。受击前一刻按 U 可以化劲 |
| J / K / L | 轻击连招（可长按） / 重击 / 气满释放绝技 |
| 1 2 3 或 Q | 切换流派或依次轮换。连招中切换会接出变招 |
| Esc / M / F | 暂停 / 静音 / 全屏 |

**回风**的飞剑去而复返，适合远处积气。**绯月**近身命中可以恢复生命，重击能把小型敌人挑空。**惊雷**按住 K 持续冲阵，受到伤害也不会被打断，松键后横扫。绯月和惊雷可以在跳起后重击落地。

一关共四段。战败可从本段重试，刷新页面后重新开始。

## 运行

静态网页，游戏逻辑和音效合成收在 `index.html`，画面使用同目录下的 `art/`。通过 GitHub Pages 直接运行，无需安装、登录或构建。

战斗人物用 Canvas 绘制，按关键姿势控制骨骼、衣带和运动轨迹。标题与三幅布景使用内置图像生成工具绘制，网页使用 WebP 文件。

<details>
<summary>美术素材与生成提示词</summary>

[title.webp](art/title.webp)

Use case: stylized-concept. A gorgeous polished hand-painted cinematic 2D wuxia action game main menu key illustration, LANDSCAPE wide 16:9 full bleed. A nocturnal Chinese water town in slanting summer rain, distant paper lanterns, jagged upturned roofs receding in layers of peacock teal and midnight ink mist. A luminous huge pale celadon moon through torn clouds behind the figure. To the RIGHT, dominating right 55 percent, dramatic dynamic half-body 3/4 back-turned portrait of an original heroic Chinese female wanderer in her late 20s with intense profile looking LEFT over her shoulder, porcelain skin, black ponytail held high with a simple bronze crescent hairpin, long fine windblown black hair and a long flowing VERMILION red sash whipping across right edge, elegant weathered bone-white wrap martial robe with hand-embroidered cloud trim over dark indigo fitted layers and lacquer guards, holding a slim reflective fantasy blade diagonally down away from her body. Expressive, painterly sharp face with a few fine red markings at eye corner. Fierce solitude. Red leaves and a few vivid orange sparks, bright atmospheric rimlight. Lavishly rendered Chinese ink-and-gouache painting meets sumptuous painted cel animation, visible bold dry brush edges, paper stipple, graphic shape rhythm, fine line details, confident anatomy, not a photograph or 3D. Full of motion. Design the left 43% in very dark petrol ink washes as negative space with a subtle distant bridge. Within it, between x 7% and 44%, y 26% and 50%, put exactly THREE large breathtaking, entirely legible, expressive OFF-WHITE hand-inked Chinese flying brush calligraphy characters "夜雨行" in one HORIZONTAL line reading LEFT to RIGHT. Big beautiful heroic title, textured dry brush with sweeping stroke tails. Only these three characters exactly. No other words, no watermarks, no letters, no other logo, no buttons, no interface. Leave the LEFT LOWER THIRD quiet dark negative space for menu added separately. Bespoke AAA game cover quality.

[town.webp](art/town.webp)

Use case: stylized-concept. Cinematic high-resolution full-bleed painted BACKGROUND PLATE for a 2D side-scrolling wuxia game. Ultrawide horizontal landscape 2.4:1 panoramic ratio. Completely EMPTY nocturnal ancient Chinese river town in the rain. Side-elevation theatrical composition, camera facing straight across a wide canal at the town, NO vanishing point road leading away. In the upper half, multiple layers of exquisite dark timber Chinese houses, wet tiled sweeping eaves, towers, willow silhouettes, behind them a softly luminous pale round moon and receding cliffs in cold smoky jade-blue rain mist. Scattered hot vermilion hanging lanterns glowing golden at their center reflected in rippling teal water, some intimate amber window light and thin lines of rain. Arched distant stone bridge silhouettes, delicate vertical red banners. In the lower midground, luminous aquamarine fog over quiet dark water keeps the scene very readable, a wood engraving feeling. The bottom 22% of the picture is a single EMPTY wide wet stone promenade in the foreground running HORIZONTALLY completely ACROSS bottom edge side-on, flat top edge parallel to the frame, slick slate cobbles and patches of puddles reflecting lanterns, no obstacles, no railings, no stairs. Deep value separation, atmospheric, moody, exquisite painterly brushwork, sumptuous hand painted 2D cel-animation art, ink wash and layered gouache with sharp strokes of light, rich muted petrol teal and prussian blue shadows, warm red accents. Beautiful and mysterious; high-end painted game stage. NO people, NO characters, no creatures, no typography, no UI, no watermark.

[alley.webp](art/alley.webp)

Use case: stylized-concept. A cinematic hand-painted BACKGROUND PLATE for a 2D side-scrolling wuxia game at midnight. Full-bleed landscape very wide 2.4:1 panorama, flat side view. A rain-soaked Chinese ancient town's old market street. A long row of traditional galleried wooden buildings, tea merchants' shuttered stalls, cloth awnings and tiled, curved roofs viewed absolutely STRAIGHT ON like a theatre backdrop, no roads going towards horizon. A small alley between the buildings showing the silhouette of a pagoda and bright cold turquoise mist. Some storefronts have low light glowing golden paper windows and glowing vermilion silk lanterns, muted dark teal fabric flutters in the rain, red thread tassels. Fog over the stones. The lower 22% is an empty, perfectly flat wet grey-blue stone road from left to right, shiny reflective puddles lined with copper color, clean horizontal ground line for video game characters with no steps or obstacles. Lush painterly 2D cel animation, expressive meticulous hand-painted gouache with dry ink edges and glowing accents of light, deep prussian blue shadows and desaturated cool jade moonbeams, warm accents. Very atmospheric and beautiful, distinctive fine details but strong value separation. The area at the bottom center behind the game characters should have a veil of mist. NO characters, no people, no writing, no user interface, no carts or foreground objects.

[stage.webp](art/stage.webp)

Use case: stylized-concept. Exquisite hand-painted BACKGROUND PLATE for a high-end 2D side-scrolling wuxia action game. A dramatic ancient Chinese festival courtyard with an empty sinister Chinese OPERA STAGE, a misty rainy moonlit night. Full-bleed wide LANDSCAPE 2.4:1 horizontal panorama. Facing squarely towards a symmetrical, elaborately intricate Chinese theatre with wide sweeping tiled roof and gold finials, lit by rows of glowing orange-red paper lanterns, silk vermilion curtains and a huge circular glowing warm moonlike backdrop on stage with the shadow of an old gnarled tree. A few crimson streamers floating. Sweeping black tree branches frame the scene, misty distant mountains of misty pale aquamarine. Luminous red autumn leaves. NO text. Subtle cold mist and diffused light across lower parts of the building. The lower 22% of picture is a long FLAT wide open EMPTY dark wet stone courtyard stretching HORIZONTALLY all the way to both left and right edges without any obstacles or railings, gradually disappearing into wet red and gold reflections and puddles in the foreground. The scene is a theatre backdrop for side-scrolling game, not looking down an alley. Dramatic hand-painted 2D cel-animation art background, assured visible brush strokes, ink wash and layered gouache with sharp edges of light. Deep indigo shadows, muted blue-green glow in the sky, brilliant rich red lantern accents. Very atmospheric and painterly. NO people, NO characters, no humans, no creatures, no typography, no UI, no border or watermark.

</details>
