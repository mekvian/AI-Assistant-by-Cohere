# Privacy Policy for Free AI Assistant

Effective date: October 5, 2026

Free AI Assistant is an independent browser extension powered by the user's
own Cohere API key. It is not affiliated with, endorsed by, or sponsored by
Cohere or Microsoft.

## Information handled

The extension may process information that the user actively provides or asks
it to use:

- Selected text.
- Current page text, title, and URL requested when the user sends a page-aware
  chat message or chooses a page action.
- The user's current chat message.
- Recent chat messages and previous assistant answers needed for the current
  follow-up request.
- Local extension settings and the user's Cohere API key.

On form-heavy pages, requested page text may include visible headings, labels,
legends, and explanatory text. Native input, textarea, and select values are
excluded from generic page-text extraction.

The extension does not automatically upload every visited page and does not
collect unrelated tabs or background browsing history.

## Local storage and chat history

The extension may store the Cohere API key, model, language, theme, sidebar
settings, draft input, chat messages, chat titles and timestamps, selected-text
previews, previous assistant answers, and bounded page context locally in
`chrome.storage.local`.

To recover a user-requested answer after the sidebar reloads, the extension
also uses browser-session extension storage for up to eight pending request
records. These can include the request message, its bounded source context,
and the answer or error. They do not include the API key. Records are removed
when their pending message is completed or deleted; records older than ten
minutes are discarded on the next read or update. Session storage is cleared
when the browser session ends. Recovery does not send the request again.

Chat history and its conversation context persist across browser restarts. On
the first sidebar opening after a browser restart, the extension starts a fresh
empty chat while retaining the latest 30 non-empty chats in Chat History. Each
chat retains its latest 50 messages.

Users can delete one saved chat or clear all chat history from Chat History.
Removing the extension or clearing its extension storage also removes locally
stored extension data. The saved API key is not displayed again after saving.

## Cohere processing

When the user clicks an AI action or sends a chat message, only the text needed
for that user-triggered request may be sent to Cohere through Cohere's API. A
sidebar chat message may include the current active page's visible text, title,
and URL so the assistant can answer about that page without requiring a summary
first. It may also include selected text, the current message, and recent chat
context or previous assistant answers when needed to understand the request.

Changing tabs or navigating does not by itself send page content to Cohere.
Fresh page context is requested only after the user sends a chat message or
chooses an AI action.

Saved chat history is not uploaded as a separate background process. Cohere
processes submitted text according to Cohere's own terms and privacy practices.

## Permissions

The extension requests only the permissions needed for its visible features.
Broad site access is optional and is used only to keep the pinned sidebar
available across ordinary webpage tabs. Granting optional access does not
automatically read or send page content.

## Tracking, advertising, and sale

Free AI Assistant does not use analytics, advertising trackers, telemetry, or
advertising. User data is not sold, rented, or used for advertising.

## User control

Users can delete chat history, clear or replace the Cohere API key, revoke
optional site access, clear extension storage, or remove the extension at any
time.

## Contact

For support, feedback, or collaboration, contact [mekvian@proton.me](mailto:mekvian@proton.me).
GitHub: [mekvian](https://github.com/mekvian).
