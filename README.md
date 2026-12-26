# Tacenda

Unsaid letters, written on a typewriter. One clean sheet of paper in an old navy blue and brass typewriter, in 3D, filling the screen, with a glimpse of the keys along the bottom. Type a letter, fold it, slide it into an envelope, write who it is for, and drop it into the unsaid box, where it stays unsent. Everyone logs in to their own box.

## Run it

Host the folder on any static host, such as GitHub Pages. To open it on your own computer, serve the folder with any small web server, for example `python -m http.server 8000`, and go to `http://localhost:8000`. It needs an internet connection.

As it comes, the page keeps accounts and letters in this site's own Firebase project, also when you open it on your own computer. To host your own copy, make your own project first, as described in [Set up Firebase](#set-up-firebase).

| File | What it is |
| --- | --- |
| `index.html` | The whole page |
| `icons/` | The typewriter icon, plain for browser tabs and detailed for a phone's home screen |
| `firebase-config.js` | Which Firebase project keeps the accounts and letters |
| `firestore.rules` | Who may read, write and burn what |
| `firebase.json` | Settings for Firebase's command line tool |

## Controls

| Action | How |
| --- | --- |
| Type | Your keyboard. On a phone, tap the paper to open the keyboard. The drawn keys work too |
| Indent | Tab runs to the next stop, and the stops are five letters apart. One Backspace takes it back |
| Delete a letter or a word | Backspace, or Ctrl + Backspace |
| Reread the page | Scroll, drag the paper, or use the arrow keys |
| Put the letter away | The small "Put in an envelope" button |
| Reach the buttons without a mouse | Shift + Tab |
| Open the box while a letter is in progress | Esc |
| Look through the box | Move the cursor along the tops of the envelopes, or scroll to go one by one. On a phone or tablet, slide a finger over them, or flick to go faster. The buttons and the arrow keys work too |
| Open a letter | Click or tap the envelope that is held up |
| Log out | "Log out" at the top of the box. On a computer it is also next to the box button while the sheet is empty |
| Download a letter | "Download .txt" or "Download PDF", right after it goes in the box or when you open it later. The PDF looks like the typed sheet |

The sheet keeps time beside the date. The time you started goes there with your first letter. The time you stopped is that of your last letter, and it is added when you put the letter in its envelope. Both stay on the letter in the box and in the downloads.

A laptop-sized window fits 90 letters on a line and 70 lines on a sheet. Larger windows fit more, and a phone fits fewer. When a sheet is full, a new one rolls in. A letter can be up to 30,000 characters long.

## Where letters are kept

Letters are saved in a Firebase database, under the account of the person who wrote them, so they are there on any device after logging in. The letter still in the typewriter is saved there too, at every pause.

- A letter stays until its writer burns it. Burning deletes it from the database, and it cannot be brought back.
- `firestore.rules` keeps accounts apart: nobody can read, change or burn a letter from another account.
- Whoever owns the Firebase project can open its database in the Firebase console, and so can read the letters in it. Tell the people who use your copy.
- Until the account has the latest words, for example without a connection, the browser holds a copy of the sheet. It is removed as soon as they are saved.
- Letters written before there were accounts are still in the browser they were written in. The page offers to move them after logging in.

## Set up Firebase

The free plan is enough and needs no card. You need a Google account and [Node.js](https://nodejs.org). Run these in this folder, with your own project id in place of `my-letters`. The id has to be one nobody else has taken.

1. Log in with your Google account.

   ```
   npx -y firebase-tools@latest login
   ```

2. Make a project. If this is your first one, open the [Firebase console](https://console.firebase.google.com) once and accept the terms there.

   ```
   npx -y firebase-tools@latest projects:create my-letters
   ```

3. Make the database. Pick the [location](https://firebase.google.com/docs/firestore/locations) nearest to you, because it cannot be changed later. This one is Singapore.

   ```
   npx -y firebase-tools@latest firestore:databases:create "(default)" --location asia-southeast1 --project my-letters
   ```

4. Turn on logging in with email, and publish the rules.

   ```
   npx -y firebase-tools@latest deploy --only auth,firestore --project my-letters
   ```

5. Show the project's settings, and copy them into the block in `firebase-config.js`. They only name the project and are safe to publish.

   ```
   npx -y firebase-tools@latest apps:sdkconfig WEB --project my-letters
   ```

## Practice without a real project

To try changes without touching real accounts, put this block in `firebase-config.js` while you work, and leave it out of your commits.

```js
const firebaseConfig = {
  apiKey: "demo",
  projectId: "demo-tacenda"
};
```

While the project id starts with `demo-`, the page uses Firebase's emulators on your own computer, and only when opened from `localhost`. They need Java 25 or newer. Accounts and letters made this way are gone once the emulators stop.

```
npx -y firebase-tools@latest emulators:start --project demo-tacenda
```

## Branches

| Branch | What it is for |
| --- | --- |
| `main` | The finished version. It should always open and work |
| `feature/<name>` | One change at a time, started from `main` and merged back when it is done |

```
git switch main
git pull
git switch -c feature/my-change
```

Commit on that branch, push it with `git push -u origin feature/my-change`, then open a pull request into `main`.

## License

MIT. See `LICENSE`.
