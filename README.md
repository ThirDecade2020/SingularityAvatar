# Singularity Avatar

[![Your website. Now talking. Try the free Singularity Avatar beta.](https://avatar.singularitymachines.si/assets/singularity-avatar-preview.png)](https://avatar.singularitymachines.si/)

**[Try the free public beta](https://avatar.singularitymachines.si/)** · [▶ Watch the promo (15 seconds, MP4)](media/SingularityAvatarPromoVideo.mp4) · [Report a bug or suggest a feature](https://github.com/ThirDecade2020/SingularityAvatar/issues) · [Singularity Machines](https://singularitymachines.si/)

Turn a website walkthrough into a narrated MP4. You guide the tour while an AI presenter reads your script. No camera, microphone or payment details required.

## Record your first demo

1. Open the beta in desktop Chrome and verify your email.
2. Load a website that allows embedded previews. Pick one feature to show.
3. Enter your script and select **Generate**. For a short introduction, try “Welcome to our shop. Here’s where you can personalize your order.”
4. Optionally select **Generate Motion** to animate the avatar. Rendering can take several minutes.
5. Start recording, share the studio tab and guide viewers through the page. Review the recording, select **Create Free MP4**, then **Download MP4**.

## What’s included

| Feature | Public beta |
| --- | --- |
| MP4 exports | Unlimited free exports, up to 60 seconds per video |
| AI narration | Check Account for your remaining attempts |
| Experimental avatar motion | Two attempts per 24 hours, up to 5.5 seconds each |

The motion limit applies to the animated narration clip. You can record a longer walkthrough with standard narration.

## How it works

The React studio synchronizes the avatar with narration playback and captures the walkthrough in your browser. A Node.js service tracks render jobs in SQLite. Our Apple Silicon server runs SoulX-FlashHead Pro through PyTorch MPS, and FFmpeg prepares the MP4 export.

This repository hosts product documentation and public feedback. The application source stays private.

## Coming next

Planned paid features include automated website tours, extended avatar motion, longer exports and priority rendering.

[Share your feedback](https://github.com/ThirDecade2020/SingularityAvatar/issues/new) with your browser version, what you tried and what happened. Issues are public, so please leave out private recordings, account details and session links.

---

Built by [Singularity Machines](https://singularitymachines.si/) · [YouTube](https://www.youtube.com/@SingularityMachinesSi)

**Maximum Creativity, Minimum Friction.**
