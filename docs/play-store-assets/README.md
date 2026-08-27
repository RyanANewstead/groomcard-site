# Play Store listing assets (starters)

These files support the Android / Play readiness review in [`../android-play-store-readiness.md`](../android-play-store-readiness.md). They are **not** a complete listing kit.

## Included

### `hi-res-icon-512.png`

- **Use:** Google Play Console → Main store listing → High-res icon
- **Spec:** 512×512, 32-bit PNG with alpha, ≤ 1024 KB, full square (Play applies the mask)
- **Source:** `/assets/app-icon.png` (1024×1024 RGB), scaled with ffmpeg (`scale=512:512,format=rgba`)
- The source art already fills the square with an opaque navy field, so the alpha channel is fully opaque. That is valid for Play.

Re-export from the original design file if you have vectors. Do not pre-round the corners.

## Not included

| Asset | Spec | Why it was skipped |
| --- | --- | --- |
| Feature graphic | 1024×500, JPEG or 24-bit PNG, **no alpha** | Needs a designed banner, not a stretched icon |
| Phone screenshots | Min 2 (recommend 4+ at 1080×1920, 9:16, no alpha) | No Android UI to capture |
| Adaptive launcher layers | Foreground / background for the APK | Belongs in the future Android repo |

Brand colours from the marketing site: background `#100713`, accent `#59d5cf`, coral `#ffb07e`.
