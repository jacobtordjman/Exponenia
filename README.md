# Exponenia

A small swipe puzzle game for phones, built with React Native.

**Status:** dormant prototype. Last changed in August 2024 ("stable version, still need a better algorithm").
Nothing is hosted or published; you run it from source on an Android emulator/phone or the iOS simulator.

## How the game works

- The board is a square grid (4x4 at the start) with your tile (blue), a target cell (green) and some blocks (dark).
- Swipe up, down, left or right: your tile slides in that direction until it hits a block or the edge.
- Your tile shows a number that starts at 1 and doubles with every swipe.
- Reach the target to finish the level. You score `2048 - (your number)`, so fewer swipes score more.
- Every 10th level the grid grows by one row and one column.
- Blocks are placed around the target with one side left open. The level generator does not check that the
  target is always reachable by sliding moves; that is the "better algorithm" the last commit mentions.

## Code layout

| Path | What it is |
| --- | --- |
| `index.js` | Registers the app; loads `App.js` |
| `App.js` | The game screen: state, swipe handling, scoring and levels |
| `src/utils/gameLogic.js` | Grid creation, block placement, sliding moves |
| `src/components/Grid.js` | Draws the grid and the player's number |
| `App.tsx` | Unused React Native template screen (left over from the starter project) |
| `__tests__/App.test.tsx` | Template render test |
| `android/`, `ios/` | Native projects (Android package `com.exponenia`) |

## Run it

Requirements: Node 18 or newer, plus the [React Native environment setup](https://reactnative.dev/docs/environment-setup)
for Android (Android Studio / SDK) or iOS (Xcode, macOS only). React Native 0.74, Yarn 3 (`packageManager` in
`package.json`), but npm works too.

```sh
npm install          # or: yarn install
npm start            # starts Metro, the JavaScript bundler; leave it running
npm run android      # in a second terminal, with an emulator or phone connected
npm run ios          # macOS only; run `bundle install && cd ios && bundle exec pod install` first
```

## Test and lint

```sh
npm test     # Jest: renders the app once
npm run lint
```

No configuration, accounts or API keys are needed.
