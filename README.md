# Secret Santa

A private Secret Santa website for a small group of friends (up to 12 people).

- Friends register on one shared link and list only the gifts they would rather NOT receive.
- You run the event from a password-protected organiser dashboard.
- The draw happens on the server, once, and is locked.
- Every friend opens a private link to meet the person they are buying for, and sees that person's "would rather not receive" list.
- **You cannot see who is paired with whom.** There is no screen, export or button that shows it.

It runs entirely on Netlify: the page, the server code (Netlify Functions) and the storage (Netlify Blobs). There is no other service or database to set up.

---

## What is in this folder

```
secret-santa/
  netlify.toml            Netlify settings (publish folder, security headers)
  package.json            One dependency: @netlify/blobs
  public/
    index.html            The whole website: every page, style and script
  netlify/
    functions/
      register.mjs        Sign-ups and list edits
      admin.mjs           Organiser login and dashboard actions
      draw.mjs            Makes the draw
      reveal.mjs          Lets each person open their own envelope
    lib/                  Shared code: storage, encryption, the matching algorithm
  test/                   Automated tests (optional to run)
  README.md  TESTING.md
```

One small change from the usual layout: `index.html` lives in a `public` folder. Netlify publishes only that folder, so your server code and tests are never downloadable by visitors.

---

## Before you start

You need two free accounts:

1. **GitHub** (github.com), to hold the project files.
2. **Netlify** (netlify.com), to run the site. Sign up with your GitHub account to make step 3 easier.

You also need to decide two things now:

- **An organiser password.** Long and unique. A password manager helps.
- **A "session secret".** Any random text of at least 16 characters (30 or more is better). Nobody will ever type it, so mash the keyboard or let a password manager generate one.

Do not use drag-and-drop deployment on Netlify. Dropping a folder onto Netlify publishes the page but does **not** run the server functions, so registration would not work. Use the GitHub route below.

---

## Deploy it (about 15 minutes)

### 1. Download and unzip
Download the ZIP, then extract it. You should see a folder called `secret-santa` containing `netlify.toml`, `package.json`, `public`, `netlify` and so on.

### 2. Put it on GitHub
1. Go to github.com and sign in. Click **+** (top right) then **New repository**.
2. Name it `secret-santa`. Choose **Private**. Click **Create repository**.
3. On the new empty repository page, click **uploading an existing file**.
4. Open the extracted folder on your computer, select **everything inside it** (`netlify`, `public`, `test`, `netlify.toml`, `package.json`, `package-lock.json`, `README.md`, and so on) and drag it all into the GitHub page. Dragging whole folders keeps their structure.
5. Wait for the upload to finish. Scroll down and click **Commit changes**.
6. Check it: on the repository page you should see the folders `netlify` and `public` and the file `netlify.toml` directly in the list, not inside another folder. If everything is inside a folder called `secret-santa`, you uploaded one level too high. Delete the repository and try again with the folder's contents.

### 3. Connect the repository to Netlify
1. Sign in at netlify.com. Click **Add new project** then **Import an existing project**.
2. Choose **GitHub** and allow access to your `secret-santa` repository.
3. Select the repository.
4. Leave the build settings as they are. Netlify reads them from `netlify.toml`. You do not need a build command. The publish directory should show as `public`.

### 4. Add your secrets (before the first deploy)
On the same screen, open **Environment variables** (if you do not see it, do this right after step 5 and then redeploy). Add:

| Name | Value |
|---|---|
| `ADMIN_PASSWORD` | your organiser password |
| `SESSION_SECRET` | your random text, 16+ characters |
| `EVENT_TIMEZONE` | optional. Defaults to `Africa/Nairobi`. This decides when a deadline "day" ends. |

Never put these in a file or in GitHub. They live only in Netlify.

Netlify occasionally renames menus. If a name here does not match, look for "Environment variables" under **Site configuration**.

### 5. Deploy
Click **Deploy**. Wait for the status to turn to **Published**. If you added variables after the first deploy, go to **Deploys**, click **Trigger deploy** then **Deploy site**. Variables only take effect on a new deploy.

### 6. Netlify Blobs permissions
There is nothing to configure. Blobs is built in, and Netlify connects your functions to it automatically when the site is deployed from Git. You do not create a database, a key or a token.

### 7. Get your link
Netlify gives your site a random address such as `https://lively-cookie-123.netlify.app`. To make it nicer, open **Site configuration**, then **Change site name**, and pick something like `our-secret-santa`. Your link becomes `https://our-secret-santa.netlify.app`.

### 8. Test it before you invite anyone
1. Open your link on your phone. You should see the welcome page.
2. Tap **Join the exchange**. Register as yourself (you can take part too, and you will not see your own assignment in advance either). Save the private code or private link it shows you.
3. Scroll to the bottom and tap **Organiser sign in**. Use your `ADMIN_PASSWORD`. You should see the dashboard with your name in the participants list.
   - If you see "The site is not set up yet", the two environment variables are missing or the site has not been redeployed since you added them.
4. Ask a friend or two to join so you have at least 3 people. (To test alone, register extra names yourself, then remove them from the dashboard before the real event.)

### 9. Run the event

1. **Share the link** with your friends.
2. In the dashboard, set the **registration deadline**, **gift exchange deadline**, **budget** and **instructions**, then **Save event details**.
3. Watch the participant list fill up. Each person's "do not want" list is visible to you, but nobody's pairing is.
4. Add **pairing restrictions** (for example, a couple who should not be paired). "Also block the reverse" blocks both directions.
5. When everyone is in, tap **Close registration**.
6. Tap **Make the draw** and confirm. If the restrictions make a draw impossible, the dashboard tells you which people are the problem and nothing is saved. Loosen a restriction and try again.
7. The dashboard now shows **Made and locked** and **Validation: Passed**.
8. Message everyone: "The draw is done. Open your private link."

### 10. What your friends do
They open the private link they saved (or go to your site, tap **I already joined** and paste their code). They tap or drag the envelope open and see:

- who they are buying for,
- that person's list under **Things they would rather NOT receive.**,
- the gift deadline, budget and your instructions.

Until the draw happens, the same link shows their own list and lets them edit it, as long as registration is open.

---

## Things you should know

### Lost codes
Each person's code is shown once and is stored only as a one-way hash. **Nobody can recover it, including you.** If a friend loses theirs, the only fix is a controlled reset (below), which redoes the draw for everyone and tells everyone it was redone. Remind people to save the link (messaging it to themselves works well).

### Resetting the draw (exceptional cases)
At the bottom of the dashboard, after a draw, open **Exceptional circumstances**. You must re-enter your password and type `RESET`. All results are deleted. Registration stays closed, and you make a new draw. Participants who open their link see a notice that this is a new draw, so nothing changes silently. The dashboard also shows how many times a reset has happened.

### Changing the organiser password
Change `ADMIN_PASSWORD` in Netlify (and `SESSION_SECRET` too, which signs everyone out), then redeploy.

### Starting over next year
Easiest: create a new site from the same repository. A new site has its own empty storage.

### Limits
- Up to 12 participants (the draw itself supports 16; the sign-up cap is 12).
- Netlify's current Free plan includes functions and Blobs, but gives you a monthly pool of 300 credits, and a site that uses it all is paused until the month ends. A site this small, with a handful of friends, uses a tiny fraction of that. Check the current numbers on netlify.com/pricing, because Netlify has changed plans before, and older accounts may be on a different plan. Your account's **Usage & billing** page shows what applies to you.
- There are no emails or notifications. You send the links yourself.
- Names may use letters, numbers, spaces, apostrophes, dots and dashes.
- Rate limits: sign-ups are limited per network (20 per 10 minutes), login attempts too (8 per 15 minutes). A group sharing one wifi network is fine at this size.

---

## Privacy: what is protected, and what is not

### How the organiser is kept out of the pairings
- The dashboard has no feature that lists, counts-by-person, exports or reveals pairings. The server code has none either.
- Each person's code is random (128 bits). The server stores only a hash of it and a public key derived from it.
- When you make the draw, each result is encrypted to its owner's public key. Only that person's code can decrypt it. **The saved data does not contain a readable pairing**, even if someone opened the storage directly.
- Opening someone else's link does nothing: the code itself is the key, there is no ID in the address to change, and wrong codes are rate limited.
- Participant codes are never stored in the browser (no cookies, no local storage). In the private link the code sits after the `#`, the part browsers do not send to servers when loading the page. The only browser cookie is the organiser's sign-in cookie, which scripts cannot read.

### Limits you should understand
This is protection against *accidentally* seeing pairings through normal use. It is not protection against a determined organiser, because **you own the Netlify account that runs the site**. Someone with that account could, in principle:

- change the server code to log codes or pairings and redeploy it, then wait for the draw;
- read server logs (this code never writes pairings or codes to logs, but modified code could);
- Netlify itself, as the host, also technically has access to what runs on its platform.

If you want to stay genuinely ignorant, simply never open the code, do not change the functions, and do not go looking in the storage. The design means that the easy paths (dashboard, API, storage browser) all show nothing readable.

Other honest notes:

- Anyone who has a person's code can open that person's envelope. People should not share their links.
- The "do not want" lists are visible to you on the dashboard by design. People sign up to a site you run, so tell them that.
- The pairing exists in the server's memory for a moment during the draw, as it must.

---

## Running the tests (optional)

You need Node.js 20 or newer.

```
npm install
npm test
```

`npm test` runs 44 automated checks against the real function code using an in-memory stand-in for Blobs. They cover registration, the draw algorithm, locking, resets, rate limits, privacy and admin access. See TESTING.md for exactly what was and was not tested.
