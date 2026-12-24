# Screen Recording Tool

A simple, browser-based tool for recording your screen and voice. Nothing to install, and nothing is uploaded anywhere. The video is saved to your own computer.

## How to use it

1. Open the tool in **Chrome or Edge** on a laptop or desktop.
2. Enter your first name, last name, and the assignment name. All three are required to record, but not to practice. The file is saved as `FirstLast-Assignment.mp4`.
3. Click **Start recording** and choose the window to share. In Chrome or Edge, a browser tab works too.
4. Talk through what you are doing. The microphone meter shows that your voice is being picked up.
5. Click **Stop**. The video saves to your Downloads folder automatically. You can preview it, and click **Save again** only if you can't find the file.
6. Upload the saved file to your assignment.

Tip: share one window, not your whole screen or the recorder page itself. Zoom in so the text is easy to read.

## For instructors: custom links

Add options to the link to customize the page for an assignment:

- `title` changes the heading
- `assignment` pre-fills the assignment name
- `checklist` shows items students must cover, separated by `|` (up to 10 items)
- `minutes` shows a suggested video length, from 1 to 120 (the timer turns red past it, and recording stops at 60% over, rounded up: 5 stops at 8)

Example:

```
index.html?title=Lab%203&assignment=Lab%203%20Walkthrough&checklist=Show%20login|Explain%20the%20config|Run%20the%20command&minutes=5
```

## Notes

- Recording stops by itself and saves the video. With `minutes` in the link, it stops at 60% over that length. Without it, it stops at 15 minutes. Students are warned first, and paused time doesn't count. To change these, edit `OVER_PERCENT` and `DEFAULT_LIMIT` near the top of the script in `index.html`.
- Chrome and Edge save an MP4. Firefox saves WebM, and the tool tells the student when that happens.
- Phones and tablets are not supported.
- Everything runs in the browser. No data leaves the student's computer.
- While recording, a backup is kept in the browser (IndexedDB). If the tab closes or crashes, reopening the page offers to recover it. The backup is deleted after saving.

## Privacy

This tool does not use cookies, analytics, trackers, or advertising, and it does not collect or send any data. The only thing it stores is a temporary recording backup in the student's own browser, deleted after saving. The page blocks itself from making network connections with a Content-Security-Policy, which you can read in the page source. The page is hosted on GitHub Pages, which, like any web host, may keep standard server logs that this tool cannot see or control.

## License

MIT. See LICENSE.
