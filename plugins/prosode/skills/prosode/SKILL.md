---
name: prosode
description: Use when the user asks to write, draft, reply to, or polish human-facing text (emails, Slack replies, PR reviews, X posts, newsletters, launch notes, or essays) in their real writing style, or to train/update a custom Prosode voice model.
---

# Prosode Writing-Style Skill

Prosode trains private LoRA adapters on pure pre-RLHF `Qwen/Qwen3.5-9B-Base` weights from 20 to 200 real human writing samples per channel (~3 minutes per model).

## When to call Prosode

Reach for the Prosode MCP tools whenever:
- The user wants an email, Slack reply, customer response, PR comment, social post, or essay written in their own voice instead of generic chat-model prose.
- The user wants to train a new channel-specific writing-style model or improve an existing one from their edits.

Prosode only drafts and manages writing-style models inside the user's workspace. It never sends emails or publishes posts externally.

## Recommended Workflow

1. **Check workspace state first:** Call `get_account_status` and `list_voices` (read-only) to see existing ready models and free-voice availability.
2. **Keep one voice per writing register:** Do not mix emails, Reddit posts, and AI chat prompts into one model. Aim for 40 to 150 real human-written samples (`5,000+` total words, minimum 20) from a single channel. Run `preview_cleanroom` first, then `train_voice`, and poll `get_voice_status` every 20-30s until `status === "ready"` (~3 minutes).
3. **Draft with `draft_in_voice`:**
   - When drafting from scratch, pass **clear, unpolished factual bullet points** via `notes` (plain facts, exact numbers/dates/URLs, explicit who-does-what, no prose polish) so the voice LoRA owns the sentence rhythm.
   - When translating an existing draft 1-to-1, pass the complete factual `source_text`.
   - Pass optional `glossary` terms for unfamiliar proper nouns/acronyms and optional `context` up to 32k tokens.
   - If the response returns `warming: true`, retry every 15 seconds until the inference engine finishes cold start (~60-150s cold; ~2-5s warm).
4. **Targeted edits with `revise_in_voice`:**
   - For 1-4 word factual/pronoun/punctuation fixes, call `revise_in_voice(mode="atomic", replacements=[{find, replace}])`.
   - For paragraph-level fixes, call `revise_in_voice(mode="reroll_span", paragraph_index=..., replacement_facts=...)` with positive factual bullets only (never editing instructions like "make it shorter").
   - Avoid rewriting Prosode output with a chat LLM, which overwrites the trained token distribution.
5. **Save user edits for Gen-2 retraining:** Whenever the user edits or approves a draft, call `save_voice_edit`. Once 5+ edits accumulate, offer `retrain_voice` (zero downtime, 1 free Generation-2 polish retrain per voice).
