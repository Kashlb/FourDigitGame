# Four Digit Challenge

A simple multiplayer four-digit guessing game hosted with GitHub Pages and Supabase.

## How to publish

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and `/(root)`, then save.
4. Open the Pages URL shown on that settings page.

## How to play

- Players open the same website on their own devices, enter a name and submit a four-digit guess while the game is active.
- The game gives no clues and does not say whether a guess is correct.
- The host opens **Host controls**, enters the host PIN, saves the secret number, and starts the game.
- The host can see all submitted guesses, choose a winner, and end the game to reveal the number.
- The game state and guesses are stored in Supabase, so the host does not need to keep the website open.

## Backend

This repository uses the existing Supabase project **GAMES**. It uses a publishable browser key and database functions with row-level security. The secret number is not returned to players until the game ends.

The host PIN is checked by the database and is not included in the website source. Keep database secrets and service-role keys out of this repository.

## Important

The host PIN is a shared passcode, not a personal account login. Do not reuse it for other accounts.
