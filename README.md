# Batiyao

Batiyao is a chat-first social app where every post can be fact-checked by the community, participation is rewarded in BuckBuck points recorded on a permissioned blockchain, and children use the same app under rules their guardian controls.

This repository holds Batiyao's public material: what the platform does and the commitments it makes to the people who use it. Batiyao's source code and internal designs are not published here.

## Get the app

| Platform | Where |
| --- | --- |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.batiyao.app) |
| iPhone | [TestFlight beta](https://testflight.apple.com/join/jp3y74zY) |
| Web | [batiyao.com](https://batiyao.com) |
| What it can do | [batiyao.com/features](https://batiyao.com/features/) |

## How it is built

Read [How Batiyao is built](docs/overview.md) for the design principles and guarantees behind each part of the platform, [Batiyao system design](docs/system-design.md) for a high-level view of how the platform fits together and how messages, calls, fact-checks and BuckBuck travel through it, and [How the Batiyao app is built](docs/app.md) for the design choices in the Android, iPhone and Google TV apps.

![Batiyao at a glance](docs/architecture.svg)

## Commitments

- **Installed apps keep working.** Platform changes are additive, so nobody is forced to update.
- **Unknown age is never assumed.** Batiyao asks for a date of birth when a feature needs one.
- **Children are reachable only with a guardian's say.** No stranger can find, follow, message, tag or play with a child unless the guardian allows it.
- **Nothing is deleted by default.** The exceptions are published: chats and stories after 48 hours, posts after the author's chosen 1 to 3 years, and the forwarding record after 180 days.
- **End-to-end encryption with no reader key.** Batiyao will never hold a key that can open end-to-end encrypted messages.
- **No third-party trackers.** Batiyao uses no outside analytics or advertising tracking.

## Policies

- [Privacy policy](https://batiyao.com/privacy)
- [Terms of service](https://batiyao.com/terms)
- [Safety and child protection](https://batiyao.com/safety)

## Contact

- Support: support@batiyao.com
- Privacy: privacy@batiyao.com
- Legal and child-safety reports: legal@batiyao.com
- Security issues: see [SECURITY.md](SECURITY.md)

Copyright © 2026 Batiyao. All rights reserved.
