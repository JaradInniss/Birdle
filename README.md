# Birdle

A five-letter word-guessing game built with Flutter, similar to Wordle. Type a guess and each letter tile changes color to show how close you are to the hidden word.

## How to play

- Enter a five-letter word in the text field and press **Enter** or the send button.
- Each letter of your guess is colored:
  - **Green**: the letter is in the word, in the right spot.
  - **Yellow**: the letter is in the word, but in a different spot.
  - **Orange**: the letter isn't in the word.
- You have **5 guesses** to find the hidden word.

## Getting started

You need the [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart SDK `^3.13.2`).

```sh
cd birdle
flutter pub get
flutter run
```

Use `flutter run -d <device>` to pick a target, for example `chrome`, `windows`, or an emulator.

## Project structure

| File | What it contains |
| --- | --- |
| [lib/main.dart](lib/main.dart) | The UI: `MainApp` (root widget), `GamePage` (the board), `Tile` (one animated letter square) and `GuessInput` (the text field and send button). |
| [lib/game.dart](lib/game.dart) | The game logic, separate from the UI: the `Game` class, the `Word` and `Letter` types, `HitType`, and the word lists. |

### Game logic

`Game` holds the state of one round and doesn't depend on Flutter:

- `guess(String)` evaluates a guess, records it, and returns the scored `Word`.
- `isLegalGuess(String)` checks whether a word is in the accepted word list.
- `didWin`, `didLose` and `guessesRemaining` report progress.
- `resetGame()` picks a new hidden word and clears the board.
- `Game(seed: n)` picks the hidden word deterministically, which is useful for testing.

Scoring handles repeated letters correctly: exact matches are counted first, and each remaining letter in the hidden word can only produce one yellow tile.

## Current limitations

This is a work in progress:

- The word lists in `game.dart` are small placeholders (5 possible answers, about 30 accepted guesses).
- The UI doesn't yet validate input, so submitting a word that isn't five letters or isn't in the list causes an error.
- There's no win or lose message, and no way to start a new game from the UI.
- There are no tests yet.

## Learn more

- [Flutter documentation](https://docs.flutter.dev/)
- [Dart language tour](https://dart.dev/language)
