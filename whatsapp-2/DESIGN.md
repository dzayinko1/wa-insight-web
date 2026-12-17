# WhatsApp 2 · Design

Use the Context Studio Contacts template as the visual reference: bordered
white cards, calm indigo selection, quiet labels and compact controls.
Contacts stay on the left, the conversation in the center and notes and tags
on the right. On phones the panels stack and the conversation scrolls independently.

| Token | Light | Dark |
| --- | --- | --- |
| Canvas | #F6F7FB | #12141D |
| Panel | #FFFFFF | #1B1E2B |
| Reading surface | #FBFBFE | #161925 |
| Text | #202840 | #EDF0FB |
| Muted text | #586683 | #AEB8D1 |
| Border | #DFE3EF | #363B50 |
| Accent | #5745C4 | #6652CF |

Use system fonts, visible keyboard focus and no decorative gradients or heavy
shadows. Theme defaults to System, with persistent Light and Dark overrides.
Never recolor photos, GIFs or emoji. Keep the UI English without rewriting
chat content. Follow new messages smoothly when Auto-scroll is on. When off,
preserve reading position; badge counts include only incoming messages.
Preserve reactions, replies, highlights, notes, tags and media captions.
Published demo data is fictional; live workspaces require private sign-in.

## Identity and hierarchy
Use two overlapping conversation shapes for the original mark: the front
bubble carries text; the rear bubble represents notes layered on a chat.
Use the same artwork in browser tabs. Native SF on Apple systems and Segoe UI
on Windows keep text sharp without fetching fonts from a third party.
Thin borders and one deliberate accent take inspiration from the
[Linear design analysis](https://getdesign.md/linear.app/design-md), without
using its artwork or copying its page. Reserve the indigo edge for the
selected contact, and keep normal contacts readable on neutral surfaces.
