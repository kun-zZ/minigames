# Reaction time test

Wait for the green, click as fast as you can, and see how your time compares with a typical person.

**Play:** https://kun-zz.github.io/minigames/reaction-time/

## How to play

1. Click the big box, tap it, or press Space or Enter to start. The box turns red and says "Wait for green…".
2. After a random wait of 2 to 5 seconds, it turns green.
3. Click, tap or press Space or Enter as fast as you can. Your time shows in milliseconds.
4. Click again to go another round.

**Clicking before it turns green** shows "Too soon!" on an amber box. That round doesn't count. Click to try again.

## What you see

| Stat | Meaning |
|---|---|
| Last | Your most recent time |
| Best | Your fastest time ever, saved in your browser |
| Average of last 5 | The average of your five most recent rounds |
| Typical person | 273 ms, the median click time on Human Benchmark's reaction test |

Under the stats, a small bar chart shows your last five tries. Taller bars are slower times. After each round you also see how many milliseconds faster or slower than typical you were.

### Ranks

| Time | Rank |
|---|---|
| under 200 ms | Lightning |
| 200 to 249 ms | Sharp |
| 250 to 299 ms | Quick |
| 300 to 399 ms | Steady |
| 400 ms and over | Sleepy |

**Reset scores** clears your best time and the session history.

## About the timing

The game starts its stopwatch the moment the box turns green, using the browser's high-resolution timer (`performance.now()`), and stops it the instant you press or tap. It listens for the press itself instead of waiting for the full click, which gives a more accurate time.

Your screen, your input device and your phone's touch delay all add a little time that the game can't see. Phone touch screens usually add some more than a desktop mouse, so compare your results loosely, especially against other devices.

The typical-person figure is typed in by hand, so it doesn't update on its own. It comes from Human Benchmark (humanbenchmark.com), which this game isn't affiliated with.

© Kunal Kumar Jain
