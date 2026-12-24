# MasterKi plugin for Claude

MasterKi connects Claude to your Anki decks. This plugin lets Claude (Claude chat, Cowork and Claude Code) turn a conversation, notes or vocabulary into flashcards, and search, edit and tidy the cards you already have. You can save cards to your MasterKi inbox as soon as you connect. To sync with your existing Anki decks, connect AnkiWeb in the MasterKi app.

The same repository is also a [Gemini CLI extension](#gemini-cli).

## What's inside

| Component | What it does |
| --- | --- |
| `.mcp.json` | Connects Claude to MasterKi's remote MCP server at `https://masterki.org/claude/mcp`: `list_decks`, `search_notes`, `read_notes`, `prepare_cards`, `add_notes`, `edit_notes`, `delete_notes`, `add_flashcards`, and `view_flashcards`. |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extension. Gemini connects to `https://masterki.org/mcp`; see the Gemini CLI section and `GEMINI.md`. |
| `skills/make-flashcards` | Tells Claude how to write good flashcards (in the style of the user's own deck, one fact per card, short answers), skip words they already have, and edit or delete cards safely. |

## Install

From the official Claude plugin directory, once listed:

```
/plugin install masterki
```

From this repository (Claude Code 2.1.275 or later, one step):

```
/plugin install masterki --marketplace harryob2/masterki-claude-plugin
```

Or add the marketplace, then install:

```
/plugin marketplace add harryob2/masterki-claude-plugin
/plugin install masterki@masterki
```

On claude.ai or the Claude desktop app: **Customize > Plugins > Add > Add marketplace**, enter `harryob2/masterki-claude-plugin`, then install MasterKi from that marketplace.

The same marketplace also lists `masterki-flashcards` from `plugins/masterki`. That copy is for a fresh Claude plugin directory submission; it provides the same tools as the root `masterki` plugin. Existing `/plugin install masterki` installs are unchanged.

## Connect your account

The first time Claude uses MasterKi, it opens a MasterKi sign-in page:

1. **Sign in or create a free account** with Apple, Google or email. If you already use the MasterKi app, you can type a pairing code from **Settings → Connect MasterKi to AI apps** instead.
2. **Choose** whether Claude's changes apply straight away or wait for your approval.
3. **Connect AnkiWeb in the MasterKi app** to sync with your existing Anki decks. Sign in to MasterKi with the same account there.

Approve waiting changes at https://masterki.org/claude/connect/changes or in the MasterKi app. To disconnect, remove the connector in Claude, or open **Settings → Connect MasterKi to AI apps** in the app.

## Usage

- "Make flashcards from this lecture summary and save them to MasterKi."
- "Turn the Spanish phrases we practised into MasterKi cards for my Spanish deck."
- "Save five cards about the causes of the First World War to MasterKi."
- "Find the cards in my Spanish deck with typos and fix them."
- "Which of my biology cards are about the cell cycle?"

## Documentation

Setup and usage: https://masterki.org/guides/connect-anki-to-claude/

## Gemini CLI

This repository is also a Gemini CLI extension. Gemini CLI uses `gemini-extension.json` and `GEMINI.md`, and connects to `https://masterki.org/mcp`, which is separate from the Claude connector.

```bash
gemini extensions install https://github.com/harryob2/masterki-claude-plugin
```

Then ask Gemini CLI to make flashcards. See `GEMINI.md` for Gemini setup and tool guidance.

## Privacy Policy

Full policy: https://masterki.org/privacy

In short:

- **What is collected:** the card text Claude sends or asks to change, the name of the AI app, and OAuth tokens (stored only as SHA-256 hashes). With deck access, MasterKi's server keeps a copy of your Anki collection without media, synced with AnkiWeb, to answer Claude's requests. MasterKi does not receive your conversation.
- **AnkiWeb:** set up AnkiWeb in the MasterKi app. MasterKi uses the linked account to sync your decks.
- **Third parties:** Claude receives the card and deck data you ask it to work with. MasterKi uses Google Firebase Authentication for MasterKi sign-in.
- **Retention:** the server copy of your collection is deleted after 30 days without use; backups last up to 7 days; access tokens 7 days and refresh tokens 365 days, or until you disconnect. Deleting your MasterKi account deletes all of it.
- **Contact:** [hello@masterki.org](mailto:hello@masterki.org)

## Support

[hello@masterki.org](mailto:hello@masterki.org) · https://masterki.org
