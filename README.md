# Four Digit Challenge

A multiplayer four-digit guessing game hosted with GitHub Pages and Supabase.

## Publish with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Choose **Deploy from a branch**.
3. Select the `main` branch and `/(root)`, then save.
4. Open the Pages URL shown in that settings screen.

## How to play

- Players open the same website on their own phones, tablets, or computers.
- Players enter a name and submit a four-digit guess.
- There are no clues and no right-or-wrong messages.
- When someone guesses the secret number, their name appears as the latest winner.
- A new random four-digit number starts automatically. The winner's name remains visible until someone wins the next round.
- Guesses and game state are saved in Supabase. The host does not need to keep the website open.

## Host controls

Open **Host controls** and enter the host PIN.

The host can:
- Start the game with a randomly generated number.
- Set a custom four-digit number instead.
- View guesses for the current round.
- Manually choose a winner.
- End a round and reveal its number.
- Reset the game and clear the winner banner.

The host controls remain available even while rounds continue automatically.

## Backend

This repository uses the existing Supabase project **GAMES**. It uses a publishable browser key and database functions with row-level security. The secret number is not returned to players while a round is active.

The host PIN is checked by the database and is not included in the website source. Keep database secrets and service-role keys out of this repository.

The host PIN is a shared passcode, not a personal account login. Do not reuse it for other accounts.
