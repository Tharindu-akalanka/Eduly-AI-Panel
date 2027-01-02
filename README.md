# Eduly Panel

Eduly Panel is a Manifest V3 browser extension that turns selected webpage or
PDF text into simplified explanations and study notes using the ApiFreeLLM
chat service.

## Features

- Open as a Chromium browser side panel
- Summarize selected text into simpler explanations, key points, examples, and
  exam-oriented notes
- Read text from webpages and, when permitted, local PDF tabs
- Fall back to copying selected text for PDF viewers or pages where direct
  selection access is unavailable
- Truncate long selections before sending them to the AI service

## Tech stack

- Chrome Extension Manifest V3
- HTML, CSS, and vanilla JavaScript
- Chrome Side Panel, Tabs, Scripting, and Clipboard APIs
- ApiFreeLLM chat API

## Install and run

There is no build step or package installation. Load the extension directly
from its repository folder:

1. Clone or download this repository.
2. Open `chrome://extensions` in Chrome (or the equivalent extensions page in
   a Chromium browser that supports the Side Panel API).
3. Turn on **Developer mode** and select **Load unpacked**.
4. Choose the folder containing `manifest.json`.
5. To use local PDF files, open the extension's **Details** and enable **Allow
   access to file URLs**.
6. Pin Eduly Panel, open a webpage or PDF, select text, open the side panel,
   and choose **Summarize Selection**. If selection extraction does not work,
   copy the selected text and retry.

## Privacy

The selected or copied text is sent to the third-party ApiFreeLLM service for
processing. The extension does not configure a user API key. Do not send
private, confidential, or sensitive material unless you have reviewed the
provider's current data-handling terms and are permitted to share it.
