<p align="center">
  <a href="https://cole-brashear.github.io/constellation-skill/media/constellation-launch.mp4"><img src="media/constellation-launch.gif" alt="Launch video: flying into a purple galaxy that turns out to be a journal, writing two lines about a call with Dad, Claude picking one of them, and that line becoming a star" width="800"></a>
  <br>
  <a href="https://cole-brashear.github.io/constellation-skill/media/constellation-launch.mp4">Watch with sound</a> · <a href="https://cole-brashear.github.io/constellation-skill/constellation/assets/constellation.html">Fly through the sample sky</a>
</p>

# Constellation

A private nightly journal you fly through. Each entry becomes a star, and each part of your life becomes its own galaxy.

- **Write** a few lines at night and press Save. Claude picks the one that matters and places the star, and you can change either.
- **Get a recap each week.** The first time you open it after Sunday, a card shows what was on your mind, what changed, and one question you left open. Every point links to your own entries. Your first recap comes after three.
- **Look back** to search every entry by word, galaxy or month, and to reread past recaps. Old stars also return after a week, a month and a year, and you can add what you think now.
- **Rate the day or add your sleep** if you like, under "Add more". Look back then shows how you've been doing, and Claude can point out what keeps coming up.

## Get your own

You need a Claude account that can make artifacts, and Claude Code or the Claude desktop app. In a terminal:

```bash
git clone https://github.com/Cole-Brashear/constellation-skill.git && mkdir -p ~/.claude/skills && cp -R constellation-skill/constellation ~/.claude/skills/
```

Start a new session and say "set up Constellation". Open the link it gives you, pick 3 to 7 galaxies and write your first entry. It works on your phone too, at the same link.

Or download [`dist/constellation.skill`](dist/constellation.skill) and unzip it into `~/.claude/skills/`.

## Who can read it

Your entries live in your own Claude account, and the page's rules let only you read them. If you leave "Let Claude read my entries" on, Claude reads an entry when you save it, and rereads up to two weeks of entries to write your weekly recap. Turn it off and neither happens. Don't make anyone an Editor of the page, because an Editor could change those rules.

You can copy everything out whenever you want: Look back, "How you've been doing", then "Export all entries". Deleting the page deletes your entries for good, so export first.

This is a place to think, and it's no substitute for talking to someone when you're struggling.

## Try it first

[Open the sample sky](https://cole-brashear.github.io/constellation-skill/constellation/assets/constellation.html) in your browser. It saves nothing. The entries are made up.

## License

[MIT](LICENSE). Use it, change it, share it.
