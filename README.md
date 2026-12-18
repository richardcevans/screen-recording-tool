# Screen Recording Tool

A simple, browser-based tool for recording your screen and voice. Nothing to install, and nothing is uploaded anywhere. The video is saved to your own computer.

## How to use it

1. Open the tool in **Chrome or Edge** on a laptop or desktop.
2. Enter your first name, last name, and the assignment name. The file is saved as `FirstLast-Assignment.mp4`.
3. Click **Start recording** and choose the screen or window to share.
4. Talk through what you are doing. The microphone meter shows that your voice is being picked up.
5. Click **Stop**, preview the video, then click **Save video**.
6. Upload the saved file to your assignment.

Tip: share a different window or your whole screen, not the recorder tab itself.

## For instructors: custom links

Add options to the link to customize the page for an assignment:

- `title` changes the heading
- `assignment` pre-fills the assignment name
- `checklist` shows items students must cover, separated by `|` (up to 10 items)
- `minutes` shows a suggested video length, from 1 to 120 (the timer turns red past it)

Example:

```
index.html?title=Lab%203&assignment=Lab%203%20Walkthrough&checklist=Show%20login|Explain%20the%20config|Run%20the%20command&minutes=5
```

## Notes

- Chrome and Edge save an MP4. Firefox saves WebM, and the tool tells the student when that happens.
- Phones and tablets are not supported.
- Everything runs in the browser. No data leaves the student's computer.

## Privacy

This tool does not use cookies, analytics, trackers, or advertising, and it does not collect, store, or send any data. The page blocks itself from making network connections with a Content-Security-Policy, which you can read in the page source. The page is hosted on GitHub Pages, which, like any web host, may keep standard server logs that this tool cannot see or control.

## License

MIT. See LICENSE.
