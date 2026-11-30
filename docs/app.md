# How the Batiyao app is built

As of November 2026. This is a public overview of the design choices in Batiyao's Android, iPhone and Google TV apps: what they do on your device and why. It is not a technical specification. For the platform behind the apps, read [How Batiyao is built](overview.md).

## In one paragraph

The Batiyao app is built for people whose connection comes and goes, who may be new to smartphones, and who may need large text. It works offline as far as it can, keeps your private work on your phone, uses AI only when you ask, and looks the same in the same places on every screen. Android, iPhone and Google TV run one shared app, so a feature behaves the same way everywhere the platform allows it.

## Design principles

- **Offline first.** Every feature is designed and tested for no connection: what you already have stays readable, what you send waits and goes when the connection returns, and the app says plainly when something needs the internet.
- **Private work stays on the phone.** Translation, voice-message transcripts, searching your own chats, reading text in a photo, and cleaning up call audio all happen on your device.
- **AI only when you ask.** Nothing is analysed by AI unless you tap for it. The AI never posts or comments by itself.
- **The same thing in the same place.** Every main screen shares one header and one bottom bar, so what you learn on one screen holds on the others.
- **Large text works everywhere.** Screens are tested at large text sizes and on small phones; layouts wrap or rearrange rather than cut words off.
- **Calls come first.** An incoming call is never hidden behind a game, a video or a keyboard.
- **Nothing is left behind.** Signing out removes your chats, media, history and settings from the phone.
- **Few requests, each with a reason.** The app does not poll the server without a cause, and keeps what it already has instead of fetching it again.

## Finding your way

- Four tabs, each with a word under its icon: **Chats**, **Posts**, **Apps** and **Profile**.
- The app can open on your chats or on posts. You choose in Settings, and your choice follows your account to a new phone. Opening on chats is offered, never forced.
- Every tab has the same header: the menu, Batiyao's name with the page's name under it, **Ask** for Batiyao AI, search and notifications. Each page adds at most one action of its own.
- With large text or on a small phone, the header keeps the page's name and Ask, and moves the rest into one menu, so nothing is cut off.
- Back from any tab returns to your first tab before leaving the app.
- Every notification opens a screen where you can act on it.

## Working offline

- Chats are kept on the phone. Messages leave Batiyao's servers after 48 hours, but stay on your phone as read-only history until you clear them.
- Posts you have seen are kept on the phone for 30 days, so search finds them offline.
- Messages and posts written offline, photos and videos included, wait on the phone and go out when the connection returns, without being sent twice.
- Opening the app with no connection never signs you out.

## Nearby chat and Close by

- With no internet, messages can travel between nearby Batiyao phones over Bluetooth. They are sealed, so phones that carry them cannot read them or see who they are from or for.
- Nearby uses Bluetooth Low Energy and only carries short text messages, to keep battery use low. It can be turned off at any time.
- **Close by** shows when a friend you chat with one to one is in direct Bluetooth range. It works both ways: if you hide from someone, you stop seeing them too. Close by does not show distance, and the phone keeps no history of who was near.

## Batiyao AI on the phone

- The AI model is a one-time, optional download and runs on your phone. Your questions and the posts and messages it reads are not sent to an AI service.
- **Ask Batiyao AI** answers from posts you have seen, with links back to each post it used, and gives fact-checks and community verdicts the most weight.
- When an answer needs the web, an adult's search runs from their own phone in a browser view they can watch, stop or take over. Searches for children and people of unknown age go through Batiyao with strict safe search.
- In a chat, a reply the AI writes for you always says it was written by AI. There is no way to send it unlabelled.
- Voice messages are transcribed on your phone, only when you tap, and the transcript is not shared.
- Posts and messages can be translated into your language on your phone.
- Chats can be searched by meaning as well as by words, on phones that can run the AI. The index is kept on the phone.
- "Is this true?" on a post or a message checks it only when you tap.

## Calls

- Background noise is reduced on the phone, on by default.
- Video keeps the person in frame as they move, using the phone's own processing.
- Video turns with the phone, and you can send a wide picture for someone watching on a TV.
- Calls recover from a change of network, such as Wi-Fi to mobile data.
- The Google TV app makes and answers calls and runs mini apps, with the TV remote in mind.

## Posts, photos and media

- Stories, posts and short videos are edited on the phone. What you see in the editor is what is posted.
- **Photo location is your choice.** When a photo carries the place it was taken, you decide whether to keep it or remove it. A child's guardian can make it always removed.
- Links to posts on other social networks play through those networks' official embeds, without signing in and without downloading their media.
- Burmese text written in the Zawgyi encoding is read and sent as standard Unicode, so everyone sees the same letters.
- You choose how long each post is kept: one, two or three years.

## Mini apps on the phone

- Mini apps run in their own space inside the app, separate from your account.
- Any interruption, such as leaving Batiyao or answering a call, closes the mini app so Batiyao and your call come first. A call that is only ringing pauses it instead.
- A mini app runs on one of your devices at a time.

## Permissions

- Each permission is explained in plain words before the phone asks for it, and you answer in the phone's own prompt. On iPhone the explanation has one button, Continue, which always leads to that prompt.
- If you decline, the app keeps working without that feature and tells you where to turn it on later.
- The app does not ask again and again.

## Accessibility

- Every screen is tested at large text sizes, up to the largest the phone offers, and on small phones. Rows wrap, buttons stack and sheets scroll instead of cutting text off.
- The main screens and the post composer are checked automatically on phones from the narrowest iPhone to large Android phones, at every text size up to the largest, with the app's own font: nothing may run off the screen or sit on top of anything else.
- Touch targets are at least 48 points.
- **Listen** reads posts and messages aloud with the phone's own voices, for people with low vision. Long posts can be summarised on the phone first.
- Controls are labelled for screen readers.

## Privacy and security on the phone

- Signing out or deleting the account removes chats, media, caches, history and settings from the phone. Downloaded AI models stay, so they don't need downloading again.
- Sign-in tokens are kept in the phone's secure storage.
- The app contains no third-party analytics or advertising trackers.
- End-to-end encryption for chats is in development; see below.

## End-to-end encryption (in development)

Encrypted chats are being built in the app now. The platform's commitments are in [How Batiyao is built](overview.md#messaging-and-calls); this is how the app keeps them.

- **No home-grown cryptography.** The app follows designs that are published and widely reviewed: the key agreement and the "double ratchet" that the Signal messenger published, with signed shared keys for groups. They are built on standard, openly specified building blocks.
- **Keys stay on your devices.** Each phone, and the TV, makes its own keys. Only the public halves go to Batiyao, so the server can pass messages on but never open them.
- **A new key for every message.** A key that leaks opens one message, not the conversation before or after it.
- **Every device gets its own copy.** A message is encrypted separately for each device of each person in the chat, your own other devices included.
- **Nobody can write as somebody else.** Group messages are signed by the device that sent them, so one member cannot pass a message off as another's.
- **Tampering is refused.** A damaged or altered message is rejected without disturbing the rest of the conversation.
- **Children's chats stay outside it**, so guardians keep the protections they have today. The app never offers the switch to a child or to an account of unknown age.
- **A choice per chat.** Encryption is on by default where everyone in the chat can use it. Either person in a one-to-one chat, or a group's admin, can turn it off, for example to use that chat on the website. Everyone in the chat is told whenever it is turned on or off, and messages already sent stay encrypted.
- **No promises early.** Until encrypted chats are available in the app, it does not describe chats as private or secure.

## Platforms

- Android phones, iPhone and Google TV.
- Each platform's rules come first. Where a platform does not allow something, the app says so rather than working around it.

Read the [privacy policy](https://batiyao.com/privacy) and [terms](https://batiyao.com/terms). Report a security issue as described in [SECURITY.md](../SECURITY.md).
