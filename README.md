![Tashkent skyline and the mountains beyond it](assets/tashkent.webp)

# Mukhammadjon Nosirov

**Software developer · C#/.NET · Kotlin · JavaScript**

I study Computer Engineering at Turin Polytechnic University in Tashkent and build apps for Windows, Android and the web. I led the pitch for [LandWatch](https://uzspace.vercel.app/#/online), which took **2nd place at the 2026 Uzspace Hackathon**.

[LinkedIn](https://www.linkedin.com/in/mukhammadjon-nosirov-82074b2b3/) · [TeleArchive downloads](https://github.com/Muhammadjon-backend/TeleArchive/releases/tag/v1.9) · [Try Handwritten Diary](https://muhammadjon-backend.github.io/handwritten-diary/)

## [TeleArchive](https://github.com/Muhammadjon-backend/TeleArchive) · Offline search for Telegram exports

I built two native apps that let you search messages, jump to a date and reopen attachments without signing in to Telegram. Both build a local SQLite index from the exported JSON.

- **Windows · C# and WPF** — The [streaming importer](https://github.com/Muhammadjon-backend/TeleArchive/blob/main/windows/TelegramImporter.cs#L99-L176) commits every 5,000 messages without loading the whole export into memory.
- **Android · Kotlin and Jetpack Compose** — The [search code](https://github.com/Muhammadjon-backend/TeleArchive/blob/main/android/app/src/main/kotlin/com/telearchive/app/data/repository/ArchiveRepository.kt#L244-L281) lets you narrow results by sender and page through older matches.

[Try a six-message sample](https://github.com/Muhammadjon-backend/TeleArchive#try-a-sample-chat) · [See how indexing works](https://github.com/Muhammadjon-backend/TeleArchive#how-search-works)

## [Handwritten Diary](https://github.com/Muhammadjon-backend/handwritten-diary) · A notebook for the browser

I built an installable notebook that responds to pen pressure and works offline after the first visit. You can write without a key. If you add a Gemini API key and press Send, the browser sends a PNG of the page to Gemini and animates the reply.

[Try the canvas](https://muhammadjon-backend.github.io/handwritten-diary/) · [Explore the pen input](https://github.com/Muhammadjon-backend/handwritten-diary/blob/main/app.js#L72-L149)

## Team projects

### [LandWatch](https://github.com/Muhammadjon-backend/LandWatch) · Satellite imagery for urban planning

Our five-person team compared Sentinel-2 images to flag possible construction changes in New Tashkent. I wrote the demo script, produced the slides and three-minute video, and handled questions from the judges.

[Open the satellite map](https://uzspace.vercel.app/#/online) · [View validation results](https://github.com/Muhammadjon-backend/LandWatch/blob/main/outputs/summary_metrics.csv) · [Team roles](https://github.com/IsMaN-programmer/Uzspace#team--roles)

### [UzBite](https://github.com/IsMaN-programmer/Cyberpunks_UzBite) · Captain, Team Cyberpunks

Our restaurant prototype follows an order from the customer’s cart to the kitchen screen and through to the courier’s delivery app.

[Two-minute demo (MP4)](https://github.com/IsMaN-programmer/Cyberpunks_UzBite/blob/main/UzBite-Demo-2min.mp4) · [Pitch deck (PPTX)](https://github.com/IsMaN-programmer/Cyberpunks_UzBite/blob/main/UzBite-Pitch-v5.pptx)
