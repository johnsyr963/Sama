<div align="center">

<img src="assets/banner.png" width="100%" alt="Sama — a Discord app that turns voice channels into a cinema">

**A Discord app that turns voice channels into a cinema.**

<img src="assets/stream.gif" width="100%" alt="Typing /stream in a Discord voice channel, picking a film on Sama's panel, and the stream following each step">

Type `/stream` in any voice channel and the room becomes a living room: films,
shows, anime, live TV, sports and YouTube, watched together, with screens that
look like a streaming app, not a bot.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-short-dark.png"><img src="assets/divider-short-light.png" width="440" alt=""></picture>

<p>
<img src="https://img.shields.io/badge/Python-3.12-201F1D?style=for-the-badge&logo=python&logoColor=EDE9E2&labelColor=201F1D" alt="Python 3.12"><img src="https://img.shields.io/badge/discord.py-2.6-201F1D?style=for-the-badge&logo=discord&logoColor=EDE9E2&labelColor=201F1D" alt="discord.py 2.6"><img src="https://img.shields.io/badge/TypeScript-Bun-201F1D?style=for-the-badge&logo=bun&logoColor=EDE9E2&labelColor=201F1D" alt="TypeScript on Bun"><img src="https://img.shields.io/badge/FFmpeg-201F1D?style=for-the-badge&logo=ffmpeg&logoColor=EDE9E2&labelColor=201F1D" alt="FFmpeg"><img src="https://img.shields.io/badge/Chromium-renderer-201F1D?style=for-the-badge&logo=googlechrome&logoColor=EDE9E2&labelColor=201F1D" alt="Chromium renderer"><img src="https://img.shields.io/badge/SQLite-FTS5-201F1D?style=for-the-badge&logo=sqlite&logoColor=EDE9E2&labelColor=201F1D" alt="SQLite FTS5">
</p>

</div>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.png"><img src="assets/divider-light.png" width="100%" alt=""></picture>

<div align="center">

Sama is a private project for [discord.gg/syria](https://discord.gg/syria). This
is a preview of what it does and how it feels. The source stays private.

**~74,000 lines Python** · **~22,000 lines TypeScript** · **4,100+ tests** · built in 8 weeks, 1,370 commits

</div>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.png"><img src="assets/divider-light.png" width="100%" alt=""></picture>

## <img src="assets/icon-tv.png" width="22" align="top"> &nbsp;See it in action

**Series night: it just keeps going.** The episode ends, Up next plays over the
credits and counts down, and the next episode starts on its own title card. The
room card follows: new episode, new picture, the bar back at the start. Nobody
touches a thing.

<img src="assets/series.gif" width="100%" alt="Ted Lasso S1:E4 ends, Up next counts down over the credits, S1:E5 starts and the room card updates">

**Match night: live scores, live everywhere.** A room opens itself for the big
match and the whole server watches together. The moment a goal goes in, the
scoreboard card in the chat redraws with the new score and scorer, and the
stream ends on its own full-time card.

<img src="assets/match.gif" width="100%" alt="Barcelona 6–1 PSG: Sergi Roberto's 95th-minute goal, the scoreboard card in Discord updating to 6–1, then the full-time card">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.png"><img src="assets/divider-light.png" width="100%" alt=""></picture>

## <img src="assets/icon-sparkles.png" width="22" align="top"> &nbsp;Highlights

- **A stream that feels like an app.** Welcome, title intros, "Previously on…",
  pause, Up next over the credits, "Still watching?", an ending with picks for
  what's next: each one a real screen with calm sound, crossfaded, never a bot's
  plain text.
- **Watch together.** Each room has one control card. Whoever started it drives,
  and anyone in the room takes over if they leave.
- **Arabic first.** Every screen, menu and reply in Arabic or English, per
  member, right-to-left done properly.
- **Subtitles that line up.** Arabic and English subtitles are matched to the
  film's own sound automatically.
- **Live sports.** Our own scoreboard with crests, score and scorers, updated
  within seconds of a goal, and match rooms that open by themselves for the big
  games.
- **One search for everything.** Films, shows, anime, channels and today's
  matches in one search, in both languages, answered in about a millisecond.
- **Built to run unattended.** Health checks, all-time history, an owner
  dashboard and alerts; a stuck stream recovers by itself.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.png"><img src="assets/divider-light.png" width="100%" alt=""></picture>

## <img src="assets/icon-code.png" width="22" align="top"> &nbsp;A peek at the code

Every screen is HTML and CSS, rendered to a picture by a headless browser. One
colour set drives them all:

```css
:root {
  --bg:    #16100f;   /* night plum-brown ground */
  --ink:   #fff4ea;   /* warm white words        */
  --mute:  #cdb8a8;
  --lamp:  #ffb86b;   /* kickers, bars, the glow */
  --rose:  #f3a3b5;   /* a server booster        */
}
```

A screen is a small template. This is the title card:

```jinja
{% block stage %}
{{ backdrop(picture_of(f), True) }}
<div class="intro-t t-shadow">
  <div class="kick">Now playing</div>
  {{ title(f.title) }}
  {% if f.code %}<div class="ep"><b>{{ f.code }}</b>{{ f.episode }}</div>{% endif %}
  <div class="by">{{ avatar(asker, photo, tier, "sm") }} {{ asker }} picked this</div>
</div>
{% endblock %}
```

And drawing one:

```python
film = Facts("movie", "The Maze Runner", year=2014, rating=7.2, minutes=113, backdrop=backdrop)
page = Path("intro.html")
page.write_text(view.intro(film, "Nour", booster=True, avatar=face))
await renderer.draw(page, Path("intro.jpg"), 1920, 1080)
```

**Built with:** Python and discord.py for the bot and its panels · TypeScript on
Bun for the streams · FFmpeg · headless Chromium, Jinja and Pillow for every
screen · SQLite with full-text search · pytest and Bun's test runner.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.png"><img src="assets/divider-light.png" width="100%" alt=""></picture>

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/mark-dark.png"><img alt="Trippixn" src="assets/mark-light.png" width="30"></picture>

Built by **[Trippixn](https://trippixn.com)** &nbsp;·&nbsp; [discord.gg/syria](https://discord.gg/syria)

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-short-dark.png"><img src="assets/divider-short-light.png" width="440" alt=""></picture>

<sub>Sama is a private bot. This repository is a preview — the source, its configuration and its content are not published.</sub>

</div>
