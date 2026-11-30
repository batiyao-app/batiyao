# How Batiyao is built

As of November 2026. This is a public overview of Batiyao's design: what the platform does and the guarantees it makes. It is not a technical specification. For a high-level view of how the platform fits together, read [Batiyao system design](system-design.md); for the choices made in the apps themselves, [How the Batiyao app is built](app.md).

## In one paragraph

Batiyao is a chat-first social app. Every post can be fact-checked by the community, participation is priced and rewarded in BuckBuck points recorded on a permissioned blockchain, and children use the same app under rules their guardian controls. Batiyao runs on its own infrastructure, on one platform shared by the Android and iPhone apps, the website and the TV app.

![Batiyao at a glance](architecture.svg)

## Design principles

- **Installed apps keep working.** Changes to the platform are additive, so nobody is forced to update to keep using Batiyao.
- **Safety checks fail closed.** When Batiyao cannot confirm that something is allowed (an age, a guardian's permission, who may see a post, a payment), it refuses rather than guesses.
- **Unknown age is never assumed.** An account is an adult, a minor, or of unknown age. Batiyao asks for a date of birth when a feature needs one, and never treats an unknown age as a child's or as an adult's.
- **Nothing is deleted by default.** Records are deactivated or flagged. The exceptions are deliberate and published: chats and stories after 48 hours, posts after the author's chosen 1 to 3 years, and the forwarding record after 180 days.
- **Our own infrastructure.** Age verification, content review, search, calls and the ledger run on Batiyao's servers. Batiyao uses no third-party analytics or advertising trackers.

## Accounts, age and guardians

- Sign in with Google, Apple or email.
- A child links a guardian with a one-time code that the child creates. Guardians can never search for children.
- Age and identity checks run on Batiyao's own servers. The document image is discarded; only the outcome is kept.
- A guardian decides what their child can do (post, share media, chat, be found, play online, use AI in mini apps) and can change it at any time. Every change is visible to the child.
- Only a person can end an established guardianship, never an automatic process.

## Posts and community fact-checking

- Any post can go to a community fact-check. Reviewers put BuckBuck behind their verdict, and accurate reviewers are rewarded.
- Fact-checking is for adults.
- The verdict appears beside the post wherever it is shown, including when it is shared into a chat.
- A phone can check whether a picture or text in a chat was already fact-checked without sending the content: it sends a one-way fingerprint, which Batiyao does not keep.
- "Is this true?" sends something from a chat to fact-checkers only when the person taps it, without their name.

## BuckBuck

- BuckBuck is earned through participation and has no cash value outside Batiyao.
- Every BuckBuck movement is recorded on a permissioned blockchain.
- Funds set aside for fact-check rewards and for creators' incentive posts are held on the ledger itself, so they can never be overspent.

## Messaging and calls

- One-to-one and group chats, voice and video calls, files, and an offline "Nearby" mode that passes messages phone to phone over Bluetooth.
- Messages and their media are removed from Batiyao's servers 48 hours after they are sent.
- **End-to-end encryption with no reader key (in development).** Batiyao will never hold a key that can open end-to-end encrypted messages. Children's chats stay outside it, so guardians keep their existing protections.
- **Forwarding record.** When someone uses Forward, Batiyao records where the message came from and who first sent it, never what it said. The record is kept for 180 days, can be looked up only for a legal request, and every lookup is recorded.
- Forwarded messages are labelled, and a message forwarded many times can only be passed on more slowly.
- A person can say "I doubt this" on a forwarded message, link, picture or video.

## Children

No stranger can find, follow, message, tag or play with a child unless the child's guardian has allowed it.

- Children who are hidden from search can only be followed with a short-lived code they share.
- Chat with a child needs a guardian-approved contact list. A child joins a group only with a guardian's approval.
- People not known to be adults see a restricted feed of accounts they follow and accounts approved as child-safe.
- Guardians never see a child's messages.
- In mini apps, children play with children of their own age group, or with an adult they already chat with and whom their guardian allows.
- Photo location is removed for children whose guardian turned location sharing off.

## Mini apps

Mini apps are small apps by outside developers that run inside Batiyao.

- Every mini app runs isolated from Batiyao and from the person's account, and never learns which Batiyao account is using it.
- Every published version is reviewed and signed, and the phone checks the signature before running it.
- Batiyao, not the mini app, handles anything sensitive: payments, photos and videos, sharing, and network access to addresses Batiyao approved.
- Ratings of mini apps are fact-checked for honesty.

Developers can start from the public [developer sample](https://github.com/batiyao-app/developer-sample).

## AI

- Batiyao's AI features are used only when the person asks, and run on the phone wherever possible.
- Any chat can switch Batiyao AI off.
- Outside AI assistants can act for a person only through a connection that person approved, limited to what they allowed, and revocable at any time. A guardian can turn this off for a child.
- Posts made through an outside assistant or a mini app are labelled as such.

## Security and privacy

- Every permission is checked on Batiyao's servers on every request. Hiding a button in the app is never the protection.
- Signing out, a ban or a guardian's change takes effect across all of a person's devices.
- Private media links are signed and expire quickly.
- Batiyao discloses information only when the law requires it and the request is valid.

Read the full [privacy policy](https://batiyao.com/privacy) and [terms](https://batiyao.com/terms).
