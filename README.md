# Big print race form

A single web page (`index.html`) that turns a horse racing form into large, plain-English race cards for phone and tablet.

- Text size from 100% to 300%, always at the bottom of the screen, plus high-contrast colors.
- Add a form from photos, a PDF, pasted text, spreadsheet rows, or by hand.
- Compare horses by speed, wins and odds; like, cross off and make notes.

Cards are saved in the browser on that device. Reading photos, PDFs and loose text uses Claude, so it only works when the page is opened as a claude.ai artifact with the `sample` capability (`{"sample":{"images":true}}`). Opened anywhere else, the page still takes spreadsheet rows, saved cards and hand entry.
