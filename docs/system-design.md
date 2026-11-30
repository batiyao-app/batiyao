# Batiyao system design

As of November 2026. A high-level view of how the platform is put together and how the main things people do travel through it. It describes design, not implementation. The guarantees behind each part are in [How Batiyao is built](overview.md), and the apps' own choices in [How the Batiyao app is built](app.md).

## The layers

Every app talks to Batiyao through one secure entry point, and behind it each service looks after one area and keeps its own records.

![Batiyao system design](system-design.svg)

- **Apps.** The Android and iPhone apps, the website and the Google TV app all use the same platform. Encryption keys, Batiyao AI and photo and video editing stay on the device.
- **One secure entry point.** Every connection is encrypted. Every request is checked on the server for who is asking and what they are allowed to do. Hiding something in an app is never the protection.
- **Services, one per area.** Accounts and guardians, posts and fact-checking, messages and calls, BuckBuck, mini apps and notifications are separate services. They ask each other through defined interfaces and never read each other's records, so a fault in one area stays in that area.
- **What they keep.** Each area keeps its own data. BuckBuck movements are recorded on a permissioned ledger. Photos and videos sit in media storage, and private ones are served only through links that expire. Nightly backups are encrypted; chats are left out on purpose, because they live only 48 hours.

## How the main things travel

### Sending a message

![How an end-to-end encrypted message travels](message-flow.svg)

1. Your phone sends the message over its live connection to Batiyao.
2. In an end-to-end encrypted chat, the phone has already encrypted it once for every device of everyone in the chat, with keys that only phones hold.
3. Batiyao delivers it at once to phones that are online and wakes the others with a push. It keeps the message for 48 hours and then removes it.
4. Each device opens its own copy. A notification about an encrypted message is decrypted on the phone too.

A chat can be end-to-end encrypted or not, chosen chat by chat; turning it on or off is announced to everyone in it. The website cannot read encrypted chats and says so, and an older app shows "update to read" rather than the message.

### Making a call

1. The call is set up over the same live connection as chat, and the other person's phones ring, through a push if the app is closed.
2. Voice and video go directly between the phones where the network allows.
3. Where it doesn't, they go through Batiyao's own relay, which also works on networks that allow only ordinary web traffic, such as many offices and hotels.
4. Group calls go through Batiyao's own media server, which sends each person only what their connection can carry.

### Fact-checking a post

1. Anyone can put a post to the community. Adult reviewers back their verdict with BuckBuck.
2. When the review closes, the verdict is attached to the post and shown wherever the post appears, including when it is shared into a chat.
3. Reviewers whose verdict matched the community's are rewarded from the stakes held for that review.
4. From a chat, a phone can check whether a picture or text was already fact-checked by sending only a one-way fingerprint of it. Batiyao never sees the content and does not keep the fingerprint. Sending something to the community ("Is this true?") happens only when the person taps it, and fact-checkers never see who sent it.

### Spending and earning BuckBuck

1. Every movement of BuckBuck is recorded on a permissioned ledger that Batiyao runs.
2. Money set aside for rewards (a review's stakes, a creator's incentive) is held by the ledger itself, so it can never be paid out twice or overspent.
3. Prices come from Batiyao, never from the app asking. A payment that cannot be confirmed is settled from the ledger's own record, never charged twice.

### Keeping children safe

1. Every request is checked against the child's guardian rules on the server, before anything happens: who may find the child, follow them, message them, add them to a group or play with them.
2. When the server cannot confirm a rule, the answer is no.
3. The rules live with the account, so they hold on every device and in every app, including mini apps and AI assistants.

### Running a mini app

1. A mini app runs in its own isolated space, served from a separate address, and learns nothing about who is using it.
2. Every version is reviewed and signed before it is published; the phone checks the signature before running it.
3. Anything sensitive — paying, picking a photo, sharing, reaching the internet — is done by Batiyao, not by the mini app.

### Connecting an AI assistant

1. A person can let an outside AI assistant act for them, through a connection they approve on Batiyao.
2. The assistant can do only what was approved, and every action is checked as it happens, so a change of mind takes effect at once.
3. What it posts is labelled as made through that assistant.

## Built to keep working

- **Installed apps keep working.** Changes to the platform are additive; new behaviour is turned on only for apps that say they support it.
- **Nothing is lost to a server problem.** A message is refused only for something wrong with the message itself; if the server is having trouble, the phone keeps it and tries again.
- **Changes ship one service at a time**, tested against the live platform before and after.
- **Features that need a decision ship switched off** until that decision is made.
