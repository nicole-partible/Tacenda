# Tacenda

Unsaid letters, written on a typewriter. One clean sheet of paper in an old navy blue and brass typewriter, in 3D, filling the screen, with a glimpse of the keys along the bottom. Type a letter, fold it, slide it into an envelope, write who it is for, and drop it into the unsaid box, where it stays unsent.

## Run it

Everything is in `index.html`. Open it in a browser, or host the folder on any static host such as GitHub Pages. It needs an internet connection the first time, to load three.js and the fonts.

## Controls

| Action | How |
| --- | --- |
| Type | Your keyboard. On a phone, tap the paper to open the keyboard. The drawn keys work too |
| Delete a letter or a word | Backspace, or Ctrl + Backspace |
| Reread the page | Scroll, drag the paper, or use the arrow keys |
| Put the letter away | The small "Put in an envelope" button |
| Open the box while a letter is in progress | Esc |
| Download a letter | "Download .txt" or "Download PDF", right after it goes in the box or when you open it later. The PDF looks like the typed sheet |

The sheet keeps time beside the date. The time you started goes there with your first letter. The time you stopped is that of your last letter, and it is added when you put the letter in its envelope. Both stay on the letter in the box and in the downloads.

A laptop-sized window fits 90 letters on a line and 70 lines on a sheet. Larger windows fit more, and a phone fits fewer. When a sheet is full, a new one rolls in. A letter can be up to 30,000 characters long.

## Where letters are kept

Letters and the current draft are saved in your browser's local storage. They are never uploaded, and clearing the browser's data deletes them.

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
