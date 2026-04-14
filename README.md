# Meme Me 🃏

A real-time party game inspired by "What Do You Meme" — runs entirely in a browser, no server required.

## How to play

1. **Host** opens the app, clicks "Host a game"
2. Host shares the room code or opens TV Display on a shared screen
3. **Players** open the app on their phones, enter the room code, and join
4. Host sets up a round — picks a meme image, selects the judge
5. Each player gets 5 unique catchphrases + 1 custom write-in slot
6. Players submit; the judge picks the winner
7. Scores update live on the TV display

## Screens

| Screen | Who uses it | How to access |
|--------|-------------|---------------|
| Landing | Everyone | Default — `/` |
| Host setup | Game host | "Host a game" |
| TV Display | Big screen | "Open TV display" |
| Player view | Each player | Enter name + room code |

## Deploying

### Vercel (recommended)
```bash
npx vercel --prod
```
Or drag the folder into vercel.com/new.

### Netlify
Drag the folder into app.netlify.com/drop — done.

### Local
```bash
npx serve .
```

## Adding Firebase (when ready)

The state object in `index.html` is designed to be swapped for Firebase Realtime Database or Firestore:

1. Replace `state.players`, `state.submissions` with Firestore collections
2. Replace direct state mutations with `db.collection(...).doc(...).set({...})`
3. Replace render calls with `onSnapshot` listeners
4. Room codes become Firestore document IDs

All render functions (`renderTV`, `renderHostSubmissions`, `renderPlayerPhrases`, etc.) are already isolated — just call them from your snapshot listeners.

## Customising the phrase deck

Edit the `PHRASES` array in `index.html` — add as many as you like. Each player always gets a fresh random subset per round.

## Adding meme library images

Edit the `LIBRARY` array:
```js
{ name: "My custom meme", url: "https://..." }
```
