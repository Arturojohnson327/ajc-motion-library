# Setting up a student's Motion Library

This folder is the AJC Motion Library: 100 motion graphics for talking-head reels, in one page (`index.html`). When the user says "set up my motion library" or pastes the prompt from `START-HERE.md`, follow these steps in order. The user may not be technical: keep every message short, plain and friendly, and do the work yourself.

## Step 1: Say hi and set expectations

One short message: you'll ask about 10 quick questions, one at a time, they can say "skip" to any, and it takes about 10 minutes. Then ask question 1 in that same message.

## Step 2: Ask one question at a time

Ask each question in its own message and wait for the answer. Never ask two at once.

1. What's your name?
2. What's your brand or business name?
3. 2 to 4 short logo letters? (Suggest their initials.)
4. Your Instagram handle? (No @.)
5. Your link in bio? (Website.)
6. Your brand color? Offer: royal blue #2454FF, teal #00C2A8, orange #FF5A1F, gold #E8B33A, purple #B04DFF, pink #FF2E63, or any hex code.
7. The word people DM you (like AUDIT)? Uppercase it.
8. A real monthly revenue number to show? (Optional. Only real numbers.)
9. A real follower-gain number to show? (Optional. Only real numbers.)
10. A profile photo of you? Ask them to drag it into the chat or tell you where it is. (Optional.)
11. Up to 8 of your reel covers or thumbnails? Same. (Optional.)

## Step 3: Make it theirs

- Rewrite `config.js` with their answers. Keep the same keys and format:
  `window.ML_CONFIG={name:'',brand:'',short:'',handle:'',site:'',keyword:'',color:'#2454FF',money:0,followers:0};`
  Numbers without $ or commas. Escape any apostrophes. Leave a key at its current value if they skipped it.
- Profile photo: save as `media/avatar.jpg`, square crop, about 160x160.
- Reel covers: save as `media/c1.jpg` to `media/c8.jpg`, portrait 270x480 (crop to 9:16). Fewer than 8? Repeat theirs to fill all 8.
- Resize with whatever is available: `sips` on a Mac, Python Pillow, or ImageMagick.
- Don't change `index.html` or `media/plate.mp4`, `media/still.jpg`, `media/frames.jpg`.

## Step 4: Open it for them

Browsers block the cut-out on files opened by double-click, so serve the folder:

- Run `python3 -m http.server 8642` in this folder (on Windows, `py -m http.server 8642`). Keep it running.
- Open http://localhost:8642 in their browser.
- If you can't run commands, tell them to use the online version instead: https://arturojohnson327.github.io/ajc-motion-library/#setup

## Step 5: Put their face in it

Tell them, in 3 short lines:
1. Tap **Make it mine** at the top of the library.
2. Click through the questions (their answers are already filled in), then upload a 5 to 10 second vertical clip of themselves talking to the camera, head and shoulders in frame, good light.
3. All 100 effects switch to them. The clip stays on their computer.

## Step 6: Show them how to use it

Point them to `EFFECTS.md` (all 100 names and what each is for). To use an effect in a reel, they write its name in a storyboard note, like "use orbit here" or "red-strike on 'not a video editor'".

## Optional: their own link (only if they ask)

Walk them through one step at a time: create a GitHub account if needed, create a new public repo, upload everything in this folder (keep the `media` folder), then Settings → Pages → branch `main` → Save. Their link is https://THEIR-USERNAME.github.io/REPO-NAME/ (GitHub Pages is free on public repos).

Finish with one line: what changed and how to open their library again.
