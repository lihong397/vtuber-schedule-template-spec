# VTuber Weekly Stream Schedule Spec, Templates & Tool Comparison (2026)

Open technical reference for **VTuber & Twitch/YouTube weekly stream schedule layouts** (`16:9`, `4:5`, `9:16` QR Story Poster), **0-byte local HTML5 Canvas rendering** for unreleased debut character art, **Discord `<t:UNIX:t>` dynamic timestamps**, and **auto-timezone Google Calendar / `.ics` share links**.

- **Try the Free Web Tool (English)**: [VtuSnap Free VTuber Schedule Maker (No Watermark, No Sign-Up)](https://2dvtubermaker.com/tools/vtuber-schedule-maker?utm_source=github.com)
- **無料Webツール（日本語・月曜始まりJST対応）**: [VtuSnap 無料VTuber配信予定表メーカー（透かしなし・0バイト送信）](https://2dvtubermaker.com/ja/tools/vtuber-schedule-maker?utm_source=github.com)
- **Interactive Spec Page (GitHub Pages)**: https://lihong397.github.io/vtuber-schedule-template-spec/
- **Machine-Readable Dataset**: [`vtuber-schedule-specs.json`](./vtuber-schedule-specs.json)

---

## 1. Recommended Canvas Sizes & Safe Margins (2026)

| Format | Resolution | Primary Platforms | Recommended Safe Margin | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **16:9 Landscape** | `1920 × 1080 px` | X (Twitter), YouTube Community, Discord, Twitch | `64 px` | Standard weekly schedule graphic; avoids X timeline cropping |
| **4:5 Portrait** | `1080 × 1350 px` | Instagram Feed, Bluesky, Threads | `56 px` | Maximizes vertical mobile feed real estate |
| **9:16 Vertical + QR** | `1080 × 1920 px` | Instagram Stories, YouTube Shorts, TikTok | `120 px` top/bottom | Leaves room for platform UI overlays + scannable QR code linking to interactive timezone card |

---

## 2. 0-Byte Local Privacy Architecture (For Unreleased Debut Art)

Many indie VTubers and debuting creators avoid cloud schedule builders because they do not want to upload unreleased transparent PNG standing art (`立ち絵`) or custom commissioned backgrounds to third-party servers.

A browser-local HTML5 Canvas pipeline solves this cleanly:
1. Load character PNGs and custom backgrounds strictly via local `URL.createObjectURL(file)` / `FileReader` in the browser — **0 image bytes leave the user's device**.
2. Composite 7 weekly slots, category badges, custom theme frames, and typography directly on an offscreen `<canvas>` and export via `canvas.toBlob(..., 'image/png')`.
3. Persist weekly slot text in `localStorage` so creators only swap titles/dates each Monday in ~30 seconds.
4. Optional **interactive fan share link (`/s/<id>`)** stores text-only schedule metadata (never uploading local PNG art), renders viewer-local timezones via `Intl.DateTimeFormat().resolvedOptions().timeZone`, offers 1-click **Google Calendar** & **`.ics`** reminders, and prints a matching **9:16 QR Story Poster** locally.

---

## 3. Discord Dynamic Timestamps (`<t:UNIX:t>`) Cheat Sheet

Instead of writing `8 PM EST / 10 AM JST / 1 AM UTC` manually, convert each slot to UNIX seconds and paste:

```text
📅 Weekly Stream Schedule
• Mon — Cozy Just Chatting: <t:1797296400:t> (<t:1797296400:R>)
• Tue — Indie Horror First Playthrough: <t:1797386400:t> (<t:1797386400:R>)
```

Discord automatically renders the exact local time for every viewer worldwide.

---

## 4. 2026 VTuber Stream Schedule Maker Comparison

| Feature | **VtuSnap Schedule Maker** | **KumoTools** | **TOKI×Table** | **Harelo Calendar / Cuehour** | **MyVTuber** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **100% Free & Zero Watermark** | ✅ Yes (no sign-up) | ✅ Mostly free | ✅ Free | ⚠️ Paid tiers | ⚠️ Watermark / limits |
| **Export Ratios** | **16:9 / 4:5 / 9:16 PNG** | 16:9 | 16:9 | Web calendar | 16:9 |
| **1-Click 9:16 QR Story Poster** | **✅ Built-in** | ❌ | ❌ | ❌ | ❌ |
| **0-Byte Local Standing Art Privacy** | **✅ 100% Canvas local** | ✅ Local | ⚠️ Partial | ❌ Cloud | ❌ Cloud |
| **Auto-Timezone + Google Cal / `.ics` Link** | **✅ Unlimited free (`/s/...`)** | ❌ | ❌ | ⚠️ Plan limits | ❌ |
| **Discord `<t:unix:t>` Generator** | **✅ 1-click copy** | ❌ | ❌ | ⚠️ Partial | ❌ |
| **Japanese UI (Mon–Sun / JST)** | **✅ Native JA + EN + ZH** | ✅ | ✅ | ⚠️ Mostly EN | ❌ EN only |

---

## 5. Related Free VTuber Browser Tools (VtuSnap)

- [Free VTuber Schedule Maker (EN)](https://2dvtubermaker.com/tools/vtuber-schedule-maker?utm_source=github.com) / [無料VTuber配信予定表メーカー (JA)](https://2dvtubermaker.com/ja/tools/vtuber-schedule-maker?utm_source=github.com)
- [Free 2.5D VTuber Stream Room Backgrounds](https://2dvtubermaker.com/vtuber-background?utm_source=github.com)
- [Free OBS Stinger Transition Maker (1080p 60fps Transparent WebM)](https://2dvtubermaker.com/tools/obs-stinger-transition?utm_source=github.com)
- [Free Browser-Local Live2D PSD Layer Checker](https://2dvtubermaker.com/tools/live2d-psd-viewer?utm_source=github.com)
- [VtuSnap Official Site — 2D VTuber Maker from 1 Image](https://2dvtubermaker.com/?utm_source=github.com)
