---
name: make-flashcards
description: Write good spaced-repetition flashcards and save them to the user's Anki decks through MasterKi, or find, fix and tidy existing cards. Use when the user asks to make flashcards, memorise something, study vocabulary, turn notes, an article or a conversation into cards, or search, edit or clean up their Anki or MasterKi decks.
---

# Flashcards with MasterKi

MasterKi connects the AI app to the user's Anki collection through AnkiWeb. The connector is free. Depending on what the account has set up, the assistant has one of two sets of tools:

- **Deck access** (`list_decks`, `search_notes`, `read_notes`, `prepare_cards`, `add_notes`, `edit_notes`, `delete_notes`): the assistant works on the user's real Anki decks. Each change either applies straight away or waits for the user to approve it, as the user chose when connecting. The tool result says which.
- **Inbox only** (`add_flashcards`): cards go to MasterKi, which puts them in Anki once the user has signed in to AnkiWeb, or holds them until they open the MasterKi app.

Use whichever tools are present. Never invent tool names.

## Write each card well

- **The user's deck sets the style.** Copy its direction, length, capitalization and separators. Use a question only if their cards do, or for facts with no deck to copy. The rules below fill in what the deck doesn't show.
- **From source material, choose; don't translate everything.** Add only useful words and phrases the user probably doesn't know, and say what you skipped.
- **One fact per card.** Split lists and multi-part answers into several cards.
- **Front: a specific prompt with one right answer.** For facts, prefer "What does the mitochondria produce?" over "Mitochondria?".
- **Back: short.** The answer first, then at most one sentence of context.
- **Use the user's own words and examples** from the conversation when they exist.
- **No yes/no questions** and no cards that can be answered from the wording of the front.
- **Language cards:** put just the word or phrase on one side and its meaning on the other, never "What does X mean?". Keep the direction the same for the whole set. Include gender or an example sentence only if the user's cards do, or there are none to copy.
- **Cloze-style facts** ("The capital of ___ is Paris") should be rewritten as a plain question, unless the user's deck is made of cloze cards.

## Adding cards

1. If the user hasn't said how many cards they want, aim for the smallest set that covers what matters (often 5–20).
2. With deck access, call `list_decks` first and pick the deck the user named or the one that clearly fits. Prefer a deck the user wrote themselves over an imported one, and ask only if several fit.
3. Call `prepare_cards` with that deck, `related_decks` and your candidate terms, with their base forms (and those of a phrase's words) in `forms`. Follow its samples: leave out `known` and `learning` terms, don't duplicate `unstudied` ones, and add a phrase only if the `words` they have don't make it obvious. `not_found` means "not in their decks", not "unknown", so skip very basic words. Without `prepare_cards`, `search_notes` the deck for its style and your key terms. With inbox only, copy any example cards the user gives.
4. Show the cards briefly, or just save them if the user asked you to go ahead.
5. Save with `add_notes` (deck access) or `add_flashcards`. Send at most 50 cards per call; split larger sets.
6. Relay the result in the user's terms: how many were added, whether they are waiting for approval (and where to approve: the MasterKi app or the review link in the tool result), any that were skipped as duplicates, and which terms you left out and why.

## Finding and changing cards

- Use `search_notes` with an Anki search string (for example `deck:Spanish tag:verbs`, `"front:*ser*"`, `is:due`, `added:7`), then `read_notes` for the full fields.
- `edit_notes` needs the `beforeHash` from `read_notes`. If an edit comes back `stale`, read the note again and redo the edit; don't guess.
- **Deleting throws away review history.** Only call `delete_notes` when the user has clearly asked for those cards to go, list what will be deleted, and set `confirm` to true only after they agree.
- Prefer small, reviewable batches over one huge change.

## Showing cards

Use `view_flashcards` to show the exact front and back of unsaved drafts, or to show existing cards by note ID after finding them with `search_notes`. Previewing leaves the collection as it was.

## Connect MasterKi to Claude

- **MasterKi account:** when prompted, sign in with Apple, Google or email. You can also use a pairing code from the MasterKi app.
- **AnkiWeb setup:** To sync with your existing Anki decks, connect AnkiWeb in the MasterKi app. You can save cards to your MasterKi inbox before linking.
- **Approval:** review changes in the MasterKi app or follow the review link in the tool result.
