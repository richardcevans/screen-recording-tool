# Screen Recording Tool

A simple, browser-based tool for recording your screen and voice. Nothing to install, and nothing is uploaded anywhere. The video is saved to your own computer.

## How to use it

1. Open the tool in **Chrome or Edge** on a laptop or desktop.
2. Enter your name and the assignment name.
3. Click **Start recording** and choose the screen or window to share.
4. Talk through what you are doing. The microphone meter shows that your voice is being picked up.
5. Click **Stop**, preview the video, then click **Save video**.
6. Upload the saved file to your assignment.

Tip: share a different window or your whole screen, not the recorder tab itself.

## For instructors: custom links

Add options to the link to customize the page for an assignment:

- `title` changes the heading
- `assignment` pre-fills the assignment name
- `checklist` shows items students must cover, separated by `|`

Example:

```
index.html?title=Lab%203&assignment=Lab%203%20Walkthrough&checklist=Show%20login|Explain%20the%20config|Run%20the%20command
```

## Notes

- Chrome and Edge save an MP4. Firefox saves WebM, and the tool tells the student when that happens.
- Phones and tablets are not supported.
- Everything runs in the browser. No data leaves the student's computer.

## Privacy

This tool does not use cookies, analytics, trackers, or advertising, and it does not collect, store, or send any data. The page blocks itself from making network connections with a Content-Security-Policy, which you can read in the page source. The page is hosted on GitHub Pages, which, like any web host, may keep standard server logs that this tool cannot see or control.

## Optional link settings

`minutes` shows a suggested video length, for example `index.html?minutes=5`.

## License

MIT. See LICENSE.
