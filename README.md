# Video Summarizer for Windows

Video Summarizer checks a selected video channel for new uploads, turns
available transcripts into short summaries and key points, and keeps a
searchable archive on your PC. **Bloomberg Markets** is the default example
source, and the built-in categories are tuned for market news.

## What you need

- A **64-bit Windows PC** with an internet connection and a folder you can write to.
- **`VideoSummarizer-Setup.exe`** from [Releases](https://github.com/manish2k10/video-summarizer-pub/releases)
  for a Windows installation or upgrade. Choose **`VideoSummarizer.exe`** to run
  without installing.
- Your own [OpenRouter API key](https://openrouter.ai/keys) with access to the models you use
  and enough OpenRouter credit for paid requests.

The EXE includes its runtime. You can run it directly without installing Python.

## First run

1. Run **`VideoSummarizer-Setup.exe`** and launch Video Summarizer from the Start
   menu. If you downloaded the standalone EXE, double-click it to launch it.
2. Open **Settings** and paste your key
   into **OpenRouter API key**.
3. Leave **Server address** blank to collect summaries on this PC. Keep the
   default source and models for your first run.
4. Click **Save**, then click **Refresh now** to check for new videos. The status
   bar shows progress. A first check may take a few minutes, and summaries depend
   on caption availability.

## Reading your summaries

- Use **Category** to narrow the list, or search by a keyword, ticker, or region.
- Click a video title to open the original in your browser.
- The app checks for new videos every **10 minutes** by default. Closing the
  window sends it to the Windows system tray. Right-click the tray icon and
  choose **Quit** to stop background checks.

## Changing the source or models

In **Settings**, paste a supported `/channel/` link or a channel ID starting with
`UC` into **Source URL or channel ID**. Use a channel from the same video
provider as the built-in source. **Reset channel** fills in Bloomberg Markets.
Click **Save** to apply the selection. Your existing summaries stay in the archive.

| Model setting | Default |
| --- | --- |
| Short transcripts | `google/gemini-3.6-flash` |
| Long transcripts (10,000 characters or more) | `meta-llama/llama-4-maverick` |

Custom OpenRouter models need to support structured outputs. Leaving the
long-transcript field blank uses the short-transcript model for every video.
**Reset models** fills both defaults. Click **Save** and confirm model changes.

## Troubleshooting

| If you see… | Try… |
| --- | --- |
| The API key is rejected | Check that you copied the full key from [OpenRouter](https://openrouter.ai/keys). |
| OpenRouter reports no usable endpoint | Check whether your account can use the configured model. If you changed the models, try **Reset models** and save. |
| No summaries appear | Check the status bar and try **Refresh now**. Some videos have no captions, and temporary source limits can delay fetching. |
| The window disappeared | Look for Video Summarizer in the system tray, including the hidden-icons menu. |

## Upgrading and keeping your archive

Quit Video Summarizer from its system tray icon and run the latest
**`VideoSummarizer-Setup.exe`**. Setup updates the existing installation in
place. On first launch, the app imports the older archive and settings and
leaves the original files in place.

From Setup version 1.3.0 onward, the installer and standalone EXE in the same
release use `%LOCALAPPDATA%\VideoSummarizer` for settings, the archive, daily
Markdown digests, and logs. If an older standalone copy stored summaries in a
separate folder, set `VIDEO_SUMMARIZER_LEGACY_DIR` to that folder before
launching the new EXE to import its archive.

Keep `.env` private because it stores your API key. The app sends video titles
and transcript text to OpenRouter to generate summaries.

## Third-party names

Video Summarizer is an independent project. OpenRouter provides model access,
YouTube hosts the supported channels, and Bloomberg is the default example
source. The project is not affiliated with, sponsored by, or endorsed by
OpenRouter, Bloomberg, or YouTube. Third-party names and marks belong to their
respective owners.
