# Rabbit Guide

Write, translate and publish museum and gallery audio guides in Rabbit Guide from Claude. Visitors play them on their own phone, with no app to install.

## What it includes

- A connection to the Rabbit Guide remote MCP server (`https://rabbit.guide/mcp`)
- A skill that guides writing scripts, adding photos, pronunciations and translations, and publishes only when you ask

## Setup

Install the plugin, then sign in to Rabbit Guide and choose what the connection may do: read only, build drafts, or build and publish.

- **Claude (web, desktop, mobile):** connect the `rabbit-guide` connector that comes with the plugin and sign in.
- **Claude Code:** run `/mcp`, select `rabbit-guide`, and sign in.

A Rabbit Guide account for a venue is required.

## Data

The plugin runs no local code and no hooks. Tool calls, including your scripts and translations, are exchanged with `rabbit.guide`. To add photos, the assistant uploads your original files to a `rabbit.guide` upload link. See the [privacy policy](https://rabbit.guide/legal/privacy).

## Example prompts

- "Create an audio guide draft from the attached exhibit notes."
- "Translate my guide into English and Korean."
- "Show which exhibits changed since the last publish."
