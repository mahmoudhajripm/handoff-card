# Handoff Card

Pass one task from your AI assistant to another person's, without sharing your chats, memory or inbox.

A Claude skill, version 0.1. You carry a short card by email or messaging app; nothing is sent automatically.

## How it works

1. **Send:** your assistant drafts a card. You see everything that will leave and approve it.
2. **Receive:** the other person's assistant treats the card as a request, not as orders, and asks before acting.
3. **Reply:** a reply card comes back with only what was asked.

Example: *"Hand off to my accountant: check my March invoices and tell me what's missing, by Friday."*

Invoices themselves travel separately; the card only names them.

## Limits

Not encryption, not proof of identity, not automatic delivery. A skill is a set of instructions, so check each card yourself. For adults only.

## Install

**Claude (web and desktop):** zip the `skills/handoff-card` folder (the folder itself at the top of the ZIP) and upload it as a skill. Steps: https://support.claude.com/en/articles/12512180-use-skills-in-claude

**Claude Code:** copy `skills/handoff-card` to `~/.claude/skills/`.

Independent project, not affiliated with or endorsed by Anthropic.

## Author

**Mahmoud Hajri**, Senior Digital & AI Transformation Advisor. Original delegation concept; drafted with AI assistance (Claude).

LinkedIn: https://www.linkedin.com/in/mahmoud-hajri/

## License

Apache License 2.0, see [LICENSE](LICENSE).
