# 12 free WebM stingers for OBS Studio

[Download the ZIP with all 12 transitions](https://github.com/ZifanWang1996/obs-stingers-webm/raw/refs/heads/main/OBS-Stingers.zip) · [Browse individual clips](clips/)

Use these overlays to hide the instant OBS cuts between two scenes. Each file is a silent 1280 × 720 WebM at 24 fps for two seconds. The first and last frames are transparent. The middle covers the whole canvas.

## Set up a transition

1. In **Scene Transitions**, select **+ → Stinger** and choose an extracted WebM.
2. Choose **Time** and enter **1000 ms** for the transition point.
3. Test between two distinct scenes before going live. The cut should happen while the screen is covered.

[Watch the 18-second timing demo](tutorials/obs-stinger-maker.mp4) · [Make a stinger with your own title and colors](https://bgrm.video/en/obs-stinger-maker?utm_source=github&utm_medium=referral&utm_campaign=obs_pack_1221)

## A black player doesn't tell you if the file is opaque

Place the WebM above a bright color source in OBS. Look at the start and end, then change the color. The middle is supposed to be opaque. We decoded the alpha plane in each file and checked frames 0, 24 and 47. Browser playback and five sampled frames alone cannot certify an entire clip.

[Watch the 18-second two-color demo](tutorials/webm-alpha-checker.mp4) · [Check five frames locally](https://bgrm.video/en/webm-alpha-checker?utm_source=github&utm_medium=referral&utm_campaign=alpha_tutorial_1221)

## Clip list

Starting soon • On air • Game time • Be right back • New follower • Live • Thank you • Replay • Welcome • Next up • Intermission • Stream ending

Published by ClearFrame (bgrm.video), independent of the OBS Project. AI-assisted development. The downloads, stinger maker and checker are free and require no account. The separate cloud background removal service uses paid credits. For problems with this pack, open an issue with the clip name and OBS version. Do not post private footage.
