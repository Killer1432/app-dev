# app-dev
My first repository
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Stranger Things — Quick Guide</title>
  <style>
    :root{
      --bg:#0f1724;
      --card:#0b1220;
      --muted:#9aa6c1;
      --accent:#ff6b6b;
      --glass: rgba(255,255,255,0.03);
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    body{
      margin:0;
      background: linear-gradient(180deg,#071022 0%, #081124 60%);
      color:#e6eef8;
      padding:32px;
      line-height:1.55;
    }
    .container{
      max-width:900px;
      margin:0 auto;
    }
    header{
      display:flex;
      gap:18px;
      align-items:center;
      margin-bottom:22px;
    }
    .poster{
      width:120px;
      height:170px;
      background:linear-gradient(180deg, rgba(255,107,107,0.12), rgba(0,0,0,0.3));
      display:flex;
      align-items:center;
      justify-content:center;
      border-radius:8px;
      box-shadow: 0 6px 18px rgba(0,0,0,0.6);
      flex-shrink:0;
    }
    h1{font-size:1.6rem;margin:0}
    .meta{color:var(--muted); font-size:0.95rem}
    section.card{
      background:var(--card);
      border-radius:12px;
      padding:18px;
      margin-bottom:14px;
      box-shadow: 0 4px 20px rgba(2,6,23,0.6);
    }
    table{width:100%;border-collapse:collapse;margin-top:10px}
    th,td{padding:10px;border-top:1px solid rgba(255,255,255,0.03); text-align:left}
    th{color:var(--muted); font-weight:600; font-size:0.95rem}
    ul{margin:8px 0 0 20px}
    blockquote{
      margin:0;
      padding:12px 14px;
      background:var(--glass);
      border-left:4px solid var(--accent);
      color:#fff;
      border-radius:6px;
    }
    pre{
      background:#021225;
      padding:12px;
      border-radius:8px;
      overflow:auto;
      color:#d7f7ff;
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, "Roboto Mono", monospace;
      font-size:0.92rem;
    }
    .tasks{list-style:none;padding-left:0}
    .tasks li{margin:6px 0}
    .btn{
      display:inline-block;padding:8px 12px;border-radius:8px;background:linear-gradient(90deg,var(--accent),#ff8b6b); color:#061225;text-decoration:none;font-weight:600;margin-top:10px;
    }
    footer{color:var(--muted); font-size:0.9rem; margin-top:18px}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="poster" aria-hidden="true">
        <strong style="font-size:0.9rem;color:var(--muted)">Poster</strong>
      </div>
      <div>
        <h1>Stranger Things — Quick Guide</h1>
        <div class="meta">Genre: Science fiction · Horror · 80s nostalgia — Creator(s): The Duffer Brothers</div>
      </div>
    </header>

    <section class="card" id="synopsis">
      <h2>Synopsis</h2>
      <blockquote>
        In the small town of Hawkins, Indiana, a group of kids uncover a secret government experiment, a parallel dimension called the Upside Down, and a mysterious girl with telekinetic powers.
      </blockquote>
    </section>

    <section class="card" id="characters">
      <h2>Main Characters</h2>
      <ul>
        <li><strong>Eleven</strong> — A girl with psychokinetic abilities.</li>
        <li><strong>Mike Wheeler</strong> — Loyal friend and leader of the group.</li>
        <li><strong>Will Byers</strong> — Central to the show's early mysteries.</li>
        <li><strong>Joyce Byers</strong> — Determined mother searching for the truth.</li>
        <li><strong>Jim Hopper</strong> — Hawkins' police chief and protector.</li>
      </ul>
    </section>

    <section class="card" id="why-watch">
      <h2>Why people watch</h2>
      <ol>
        <li>Nostalgic 1980s atmosphere</li>
        <li>Strong ensemble cast and friendships</li>
        <li>Horror mixed with heartfelt family drama</li>
        <li>High production values and suspenseful mysteries</li>
      </ol>
    </section>

    <section class="card" id="facts">
      <h2>Quick facts</h2>
      <table>
        <tr><th>Item</th><th>Info</th></tr>
        <tr><td>First released</td><td>2016</td></tr>
        <tr><td>Typical episode runtime</td><td>40–75 minutes</td></tr>
        <tr><td>Tone</td><td>Suspenseful, emotional, occasionally humorous</td></tr>
        <tr><td>Target audience</td><td>Teens &amp; adults who enjoy sci-fi/horror</td></tr>
      </table>
    </section>

    <section class="card" id="watchlist">
      <h2>Watch checklist</h2>
      <ul class="tasks">
        <li>☑ Start at <code>S01E01</code></li>
        <li>☐ Finish Season 1</li>
        <li>☐ Discuss favorite episode with a friend</li>
        <li>☐ Rewatch the finale</li>
      </ul>
      <a class="btn" href="https://www.netflix.com/title/80057281" target="_blank" rel="noopener">Open on Netflix</a>
    </section>

    <section class="card" id="json">
      <h2>Example JSON (watchlist snippet)</h2>
      <pre>{
  "title": "Stranger Things",
  "seasons": 4,
  "nextToWatch": "S02E03",
  "favoriteCharacter": "Eleven"
}</pre>
    </section>

    <footer>
      <div>Quote: “Friends don't lie.” — Eleven</div>
      <div style="margin-top:8px;color:var(--muted)">Tip: For the best experience, watch with subtitles on for emotional scenes.</div>
    </footer>
  </div>
</body>
</html>
