[По-русски · Снеговик в тумане](RU.md) · [English discussion](https://github.com/benhurrr/snowman-animation/discussions/1) · [Обсуждение на русском](https://github.com/benhurrr/snowman-animation/discussions/2)

# The Snowman Who Found Midnight

[![Watch the full Pub Sound Edition](https://i.ytimg.com/vi/uE3uo2r8R3E/hqdefault.jpg)](https://youtu.be/uE3uo2r8R3E)

[Watch the full film · 2 min 17 sec](https://youtu.be/uE3uo2r8R3E) · Tin Doll Soul · Blue Soup Red

[Skip to 0:21](https://youtu.be/uE3uo2r8R3E?t=21) and listen to the people in the pub. A door falls on the snowman. Someone gasps on the left. A fraction of a second later, somebody on the right catches up.

That little gap is my favourite way to explain how the pub works. There are two audiences for this film. You’re watching Ned sing, and the people sitting around him are watching a puppet show. They get to have opinions about it.

## Start with the song and a table of cues

I wrote the lyrics and story. The music and artwork were made with AI tools. For the animation we used a cast sheet, 24 storyboard pictures and a plain text file with 44 cues. Here’s a shortened piece of the original plan.

| Time in seconds | Drawing | Direction |
| --- | --- | --- |
| 0.00 | 07 | Keep the pub out of sight. A snowman listens for a clock. |
| 2.55 | 01 | Pull back past the edge of the stage. What looked like fog turns out to be pipe smoke. |
| 6.80 | 03 | Hold the pendulum still. Put out the candles one at a time. |
| 8.70 | 02 | Bring Ned close. Let one eye open late. |

Those numbers on the drawings saved a lot of renaming. If you move a shot, move its row. If you come back to the band, use the same picture and change who’s playing. Our bass player had to sleep through the opening.

## Give the animator a ten-second problem

For the handmade look we tried three excerpts in one short render. At 24 fps the first got 96 frames, the next 70 and the last 74. That made it easy to compare changes to the faces and the light without rendering the whole song.

The test used Python, OpenCV and NumPy. ChatGPT helped build the test. Claude fixed a candle in the third pass and rendered the result. The trick was to paint the old flame out of the picture first. Otherwise, when the moving flame leans over, the original one is still burning underneath.

Here’s how I’d brief Claude or Codex for that pass if you’re trying it with your own drawing.

> Save a clean copy of the background with the flame removed. Keep the wick. Put the new flame on a transparent layer and anchor its base to the wick. Move the tip. Export a contact sheet of the widest bends so I can check for a second flame.

Check the stills, then play the shot at speed. A perfectly clean edge can still look odd if the flame slides off the wick.

## Give the people in the pub time to react

The sound mix has a room track and a separate list of events. Here are three entries from the effects pass. The pan scale runs from −1 on the left to +1 on the right.

| Seconds | Sound | Pan |
| --- | --- | --- |
| 23.167 | Door hits | −0.08 |
| 23.376 | First gasp | −0.50 |
| 23.472 | Second gasp | +0.40 |

For a quick experiment, put two different reactions on separate tracks. Line both up with the impact, listen, then try these offsets. This little Python calculation gives you the positions in a 48 kHz session.

```python
rate = 48_000
impact = 23.167
for sound, time in [('left', 23.376), ('right', 23.472)]:
    print(sound, round((time - impact) * rate), 'samples after impact')
```

That gives you 10,032 and 14,640 samples. Keep the song running while you set the levels. A gasp that sounds lovely on its own can swallow the end of a word.

Codex also helped with the upload work. For the final check, play the public copy from the beginning. There are several cuts of this film around. The one linked above is the **Pub Sound Edition**.

Vitali · Lyrics and story

[YouTube](https://www.youtube.com/@BlueSoupRed) · [Instagram](https://www.instagram.com/bluesoupred/) · [TikTok](https://www.tiktok.com/@bluesoupred) · [Facebook](https://www.facebook.com/1554182867776583/) · [VK](https://vkvideo.ru/@bluesoupred)
