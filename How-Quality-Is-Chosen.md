This is what **Auto Choose** does every time it checks a video.

## The four steps

1. **Display limit** — screen height × device pixel ratio, using the 16:9 fit so portrait and
   ultrawide screens are handled correctly.
2. **Your limits** — kept between the minimum and maximum set in [Settings](Settings).
3. **Source limit** — never above what the video offers.
4. **Availability** — the best quality the player offers at or below the target.

On YouTube that quality is set through the player. On Patreon it becomes the ceiling for the
stream's own quality switching.

## Quality steps

The extension works with these steps, from low to high:

```
144p  240p  360p  480p  720p  1080p  1440p  2160p (4K)  4320p (8K)
```

The display limit is rounded down to the nearest step. So a screen that can show 1200 lines gets
1080p, not 1440p.

## Display limit

The extension reads the screen's width and height and the device pixel ratio (your scaling
setting). It then works out how tall a 16:9 video can be on that screen:

- On a normal 16:9 screen this is just the screen height.
- On a portrait or narrow screen the width is the limit, so the height is `width × 9 / 16`.
- On an ultrawide screen the height is the limit, the same as on a 16:9 screen.

That height is multiplied by the device pixel ratio, because with scaling the browser reports
fewer pixels than the panel really has.

## Examples

These come from the project's unit tests (the portrait row is worked out from the 607 lines the
test checks), with every quality available and no limits set:

| Screen | Scaling | Picked |
| --- | --- | --- |
| 1920 × 1080 | 100% | 1080p |
| 2560 × 1440 | 100% | 1440p |
| 3840 × 2160 | 100% | 2160p |
| 2560 × 1440 (a 4K panel) | 150% | 2160p |
| 3440 × 1440 (ultrawide) | 100% | 1440p |
| 1366 × 768 | 100% | 720p |
| 1080 × 1920 (portrait) | 100% | 480p (the 16:9 fit is 607 lines) |

And how the other steps change the result on a 4K screen:

| Situation | Picked |
| --- | --- |
| Maximum set to 1080p | 1080p |
| Video only goes up to 1080p | 1080p |
| Video only offers 360p and 720p | 720p |

## When nothing fits

If every quality the video offers is above the target, the extension picks the lowest one the video
has. It never asks the player for a quality the video doesn't offer.

## The default maximum

The default maximum is 2160p (4K). On an 8K screen you need to raise the maximum to 4320p in
[Settings](Settings) to get 8K.

## A quality you pick yourself

On Patreon you can pick a quality with the
[quality button](Using-Actual-Units#the-patreon-quality-button). That choice skips all four steps:
it wins over Auto Choose and the minimum and maximum limits, until you pick *Auto Choose* again or
reload the page.

## See also

- [Design decisions](Design-Decisions#why-the-169-fit) for why it works this way
- [Settings](Settings)
