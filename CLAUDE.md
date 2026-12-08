# Setting up a student's motion library

When the user says "set up my motion library" (or anything like it), do this.

## Ask one question at a time
Ask each question in its own message and wait for the answer before the next. Keep it short and friendly. Skip a question if they say so.

1. Your name?
2. Your brand or business name?
3. 2 to 4 short logo letters (suggest their initials)?
4. Instagram handle (no @)?
5. Link in bio (website)?
6. Brand color? Offer: royal blue #2454FF, teal #00C2A8, orange #FF5A1F, gold #E8B33A, purple #B04DFF, pink #FF2E63, or any hex.
7. The word people DM them (like AUDIT)? Uppercase it.
8. A real monthly revenue number to show (optional)?
9. A real follower-gain number to show (optional)?
10. A profile photo: ask them to drag it into the chat or give the file path (optional).
11. Up to 8 reel covers: same (optional).

## Then do the work
- Write the answers into `config.js` (same keys: name, brand, short, handle, site, keyword, color, money, followers). Numbers without $ or commas.
- Profile photo: save as `media/avatar.jpg`, square, about 160x160 (`sips -Z 160` on a Mac).
- Reel covers: save as `media/c1.jpg` to `media/c8.jpg`, 270x480 portrait. If they give fewer than 8, repeat theirs to fill all 8.
- Don't change `index.html`.

## Their own footage
Tell them to open their library link, tap **Make it mine** and upload a 5 to 10 second vertical clip of themselves. The page cuts them out on their device; nothing is uploaded.

## Publishing their own link (only if they ask)
Walk them through, one step at a time: create a GitHub repo, upload these files (keep the `media` folder), then Settings → Pages → branch `main` → Save. Their link is https://THEIR-USERNAME.github.io/REPO-NAME/

Finish by telling them in one line what changed and their link.
