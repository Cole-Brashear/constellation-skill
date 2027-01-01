---
name: constellation
description: Sets up Constellation, a private nightly journal that looks like a 3D night sky, as a page in the user's own Claude account. Each entry becomes a star in a galaxy for one part of their life, such as family, work or faith. Use when the user says "set up Constellation", "/constellation", "make my sky", asks for the star or galaxy journal, or wants to update, back up or remove the one they have.
---

# Constellation

One finished page, `assets/constellation.html`, published to the user's own Claude account. They pick their galaxies on the page itself, so setup needs no questions from you.

The page only saves when it runs on claude.ai as an artifact with a database. Opened as a local file it shows a sample sky and saves nothing.

## Set it up

1. **Look for an existing one.** List the user's artifacts and look for one titled "Constellation". If there is one, give them its link and ask whether they want it updated. Never publish a second one over it, and never open or read their entries to check.
2. **Publish the page as it is.** Publish `assets/constellation.html` as `index.html`, titled "Constellation", with the icon word "star". Don't rewrite, shorten or restyle it.
3. **Give it storage and Claude**, using exactly these capabilities:

   ```json
   {"db": {"rules": [{"path": "", "read": "owner", "write": "owner"}]}, "sample": {}}
   ```

   With Claude Code's built-in Artifact tool, pass them when you publish. With the claude-artifacts connector, publish first, then call `declare_capabilities`.
4. **Check the rule took.** Read the database rules back. Both read and write must say `owner`. If they don't, fix that before you give out the link.
5. **Hand it over** in three short lines: the link, "pick 3 to 7 galaxies, then write tonight's entry", and the privacy note below.

If you have no way to publish an artifact here, say so, and tell them to run this in Claude Code or the Claude desktop app while signed in.

## Privacy note to give them

"Only your account can open your entries. When you save one, Claude reads it to pick the key line and the galaxy, and it rereads your recent entries to write a weekly recap. You can turn both off on the setup screen. Keep the page private: don't make anyone an Editor of it."

## Later requests

- **Update to a newer version:** publish the new file to the same artifact, with the same capabilities. Entries live in the database, so they stay. Don't delete and recreate it. If their version had no weekly recap, tell them it's new: Claude rereads their entries for it, and the first one waits until they tap the card.
- **Back up:** on the page, Look back, "How you've been doing", then "Export all entries".
- **Change galaxies:** on the page, Look back, then "Your galaxies". Look back appears after the first entry. Stars from a removed galaxy move to Unsorted. Adding a starter galaxy again brings its stars back.
- **Add old journal entries:** ask first, because it means you read them. Write each to `entries/<YYYY-MM-DD>` as `{date, kind: "night", text, line, theme, scores: {}, sleepH: null, later: []}`. `line` is copied word for word from the entry, and `theme` is a galaxy id from `settings/sky`. Skip dates that already have an entry and tell the user which.
- **Remove it:** deleting the artifact deletes every entry for good. Offer the export first and get a clear yes.

## Rules

- Don't read, summarize or quote entries unless the user asks for that in this conversation.
- Never put a user's real entries in a screenshot, video or example. The page's sample sky is made up and safe to show.
