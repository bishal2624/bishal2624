# Everything for the profile README is in this one file.
# To change your details, edit the config.json section below.
name: Profile cards
on:
  schedule:
    - cron: '30 0 * * *'
  workflow_dispatch:
  push:
    paths: ['.github/workflows/profile-cards.yml', 'profile/photo.jpg']
permissions:
  contents: write
jobs:
  render:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - name: Write project files
        run: |
          mkdir -p profile

          # ===== profile/config.json =====
          cat > profile/config.json <<'END_OF_FILE'
          {
            "username": "bishal2624",
            "name": "BISHAL",
            "role": "CS student building full-stack and AI/ML projects",
            "location": "Pune, India",
            "photo": "profile/photo.jpg",
            "about": [
              { "message": "looking for SDE and AI/ML internships", "date": "now" },
              { "message": "getting stronger at backend, REST APIs, SQL and applied AI", "date": "now" },
              { "message": "open to open-source collaboration and hackathons", "date": "now" },
              { "message": "studying B.Tech Computer Engineering at PCU", "date": "ongoing" },
              { "message": "studying BS Applied AI and Data Science at IIT Jodhpur", "date": "ongoing" }
            ],
            "stack": ["JavaScript","TypeScript","Python","C++","React","HTML5","Node.js","Django","MySQL","PostgreSQL","MongoDB","Docker","AWS","Google Cloud","Git","Figma"],
            "projects": [],
            "links": [
              { "label": "LinkedIn", "url": "https://www.linkedin.com/in/bishal-saha-iitj/" },
              { "label": "GitHub", "url": "https://github.com/bishal2624" },
              { "label": "Email", "url": "mailto:bishalsahaa26@gmail.com" },
              { "label": "WhatsApp", "url": "https://wa.me/919960085088" }
            ],
            "colors": {
              "light": { "card": "#FBF3EC", "border": "#EAD3CC", "text": "#1E0B0C", "dim": "#7A5E5A", "shades": ["#F1E2DD","#F7C6BF","#F08A80","#E1141A","#9A0B10"] },
              "dark": { "card": "#140A0B", "border": "#2E1A1C", "text": "#FBF3EC", "dim": "#A98F8B", "shades": ["#24100F","#5A0D12","#9A1218","#E1141A","#FF5A5E"] }
            }
          }
          END_OF_FILE

          # ===== package.json =====
          cat > package.json <<'END_OF_FILE'
          {
            "name": "profile-cards",
            "private": true,
            "type": "module",
            "scripts": { "fetch": "node profile/fetch.mjs", "render": "node profile/render.mjs" },
            "dependencies": { "@fontsource/jetbrains-mono": "5.1.0", "sharp": "0.33.5", "simple-icons": "13.21.0", "subset-font": "2.4.0" }
          }
          END_OF_FILE

          # ===== profile/fetch.mjs =====
          cat > profile/fetch.mjs <<'END_OF_FILE'
          import { mkdir, readFile, writeFile } from 'node:fs/promises';
          const token = process.env.GITHUB_TOKEN;
          if (!token) { console.log('No GITHUB_TOKEN set, skipping fetch.'); process.exit(0); }
          const { username } = JSON.parse(await readFile('profile/config.json', 'utf8'));

          async function gql(query, variables) {
            const r = await fetch('https://api.github.com/graphql', {
              method: 'POST',
              headers: { Authorization: `bearer ${token}`, 'User-Agent': 'profile-cards' },
              body: JSON.stringify({ query, variables })
            });
            const j = await r.json();
            if (!r.ok || j.errors) throw new Error(JSON.stringify(j.errors ?? j));
            return j.data;
          }
          const repoFields = `name url description stargazerCount primaryLanguage { name color }
            repositoryTopics(first: 3) { nodes { topic { name } } }`;
          const { user } = await gql(`query($u: String!) { user(login: $u) {
            avatarUrl(size: 400) followers { totalCount } pullRequests { totalCount } issues { totalCount }
            pinnedItems(first: 4, types: REPOSITORY) { nodes { ... on Repository { ${repoFields} } } }
            contributionsCollection { totalCommitContributions contributionCalendar {
              totalContributions weeks { contributionDays { date contributionCount } } } } } }`, { u: username });

          const repos = [];
          let cursor = null, page;
          do {
            page = (await gql(`query($u: String!, $c: String) { user(login: $u) {
              repositories(first: 100, after: $c, ownerAffiliations: OWNER, isFork: false, privacy: PUBLIC,
                orderBy: { field: STARGAZERS, direction: DESC }) {
                totalCount pageInfo { hasNextPage endCursor }
                nodes { ${repoFields} languages(first: 20) { edges { size node { name color } } } } } } }`,
              { u: username, c: cursor })).user.repositories;
            repos.push(...page.nodes); cursor = page.pageInfo.endCursor;
          } while (page.pageInfo.hasNextPage);

          const langs = {};
          for (const r of repos) for (const { size, node } of r.languages.edges) langs[node.name] = (langs[node.name] ?? 0) + size;
          const pinned = user.pinnedItems.nodes;
          const featured = [...pinned, ...repos.filter(r => r.name !== username && !pinned.some(p => p.name === r.name))].slice(0, 4);
          const cc = user.contributionsCollection;
          const data = {
            days: cc.contributionCalendar.weeks.flatMap(w => w.contributionDays.map(d => ({ date: d.date, count: d.contributionCount }))),
            total: cc.contributionCalendar.totalContributions,
            commits: cc.totalCommitContributions,
            prs: user.pullRequests.totalCount,
            issues: user.issues.totalCount,
            stars: repos.reduce((s, r) => s + r.stargazerCount, 0),
            repos: page.totalCount,
            followers: user.followers.totalCount,
            languages: langs,
            featured: featured.map(r => ({ name: r.name, url: r.url, description: r.description ?? '',
              language: r.primaryLanguage?.name ?? '', tags: r.repositoryTopics.nodes.map(n => n.topic.name) }))
          };
          await mkdir('profile/data', { recursive: true });
          await writeFile('profile/data/github.json', JSON.stringify(data, null, 2));
          const avatar = await fetch(user.avatarUrl);
          if (avatar.ok) await writeFile('profile/data/avatar', Buffer.from(await avatar.arrayBuffer()));
          console.log('Saved profile/data/github.json');
          END_OF_FILE

          # ===== profile/render.mjs =====
          cat > profile/render.mjs <<'END_OF_FILE'
          import { mkdir, readFile, writeFile } from 'node:fs/promises';
          import { createHash } from 'node:crypto';
          import { existsSync } from 'node:fs';
          import sharp from 'sharp';
          import * as icons from 'simple-icons';
          import subsetFont from 'subset-font';

          const cfg = JSON.parse(await readFile('profile/config.json', 'utf8'));
          const data = existsSync('profile/data/github.json') ? JSON.parse(await readFile('profile/data/github.json', 'utf8')) : sample();
          const font = w => readFile(`node_modules/@fontsource/jetbrains-mono/files/jetbrains-mono-latin-${w}-normal.woff2`);
          const fonts = { 400: await font(400), 700: await font(700) };

          function sample() {
            let s = 7; const rnd = () => (s = (s * 16807) % 2147483647) / 2147483647;
            const days = Array.from({ length: 364 }, (_, i) => ({
              date: new Date(Date.UTC(2026, 0, 4 + i)).toISOString().slice(0, 10),
              count: i > 200 && i < 213 ? 1 + Math.floor(rnd() * 8) : rnd() < 0.5 ? 0 : Math.floor(rnd() * 9) }));
            return { sample: true, days, total: days.reduce((a, d) => a + d.count, 0), commits: 240, prs: 18, issues: 7, stars: 12, repos: 20, followers: 9,
              languages: { JavaScript: 40, Python: 30, TypeScript: 15, 'C++': 10, HTML: 5 }, featured: [] };
          }

          const esc = s => String(s).replace(/[&<>"']/g, c => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&apos;' }[c]));
          const fit = (s, n) => [...s].length > n ? [...s].slice(0, n - 1).join('') + '…' : s;
          const hash = s => createHash('sha1').update(s).digest('hex');

          // One card: collects shapes, text (for font subsetting) and keyframes.
          class Card {
            constructor(w, h, mode, label, T = 12) {
              Object.assign(this, { w, h, T, label, mode, c: cfg.colors[mode], body: '', chars: { 400: new Set(), 700: new Set() }, css: new Map() });
            }
            // class that shows an element at `t` seconds; it clears near the end of the loop
            at(t, kind = 'pop') {
              const name = `${kind}${Math.round(t * 20)}`, p = (t / this.T * 100).toFixed(2), q = ((t + .45) / this.T * 100).toFixed(2);
              const from = { pop: 'opacity:0;transform:scale(.2)', drop: 'opacity:0;transform:translateY(-60px)', flip: 'opacity:0;transform:scaleX(0)', fade: 'opacity:0' }[kind];
              this.css.set(name, `@keyframes ${name}{0%,${p}%{${from}}${q}%,93%{opacity:1;transform:none}97%,100%{${from}}}.${name}{animation:${name} ${this.T}s infinite both;transform-box:fill-box;transform-origin:center}`);
              return name;
            }
            rect(x, y, w, h, fill, cls = '', extra = '') {
              this.body += `<rect x="${x}" y="${y}" width="${w}" height="${h}" rx="${Math.min(4, w / 5)}" fill="${fill}"${cls ? ` class="${cls}"` : ''} ${extra}/>`;
            }
            text(x, y, str, { size = 20, fill = this.c.text, weight = 400, anchor = 'start', cls = '' } = {}) {
              for (const ch of String(str)) this.chars[weight].add(ch);
              this.body += `<text x="${x}" y="${y}" font-size="${size}" font-weight="${weight}" fill="${fill}" text-anchor="${anchor}"${cls ? ` class="${cls}"` : ''}>${esc(str)}</text>`;
            }
            icon(name, x, y, size, cls = '') {
              const alias = { 'C++': 'cplusplus', 'Node.js': 'nodedotjs', AWS: 'amazonwebservices', 'Google Cloud': 'googlecloud', Email: 'gmail' };
              const slug = (alias[name] ?? name).toLowerCase().replace(/[^a-z0-9]/g, '');
              const i = icons['si' + slug[0]?.toUpperCase() + slug.slice(1)];
              const g = i
                ? `<path d="${i.path}" fill="${this.c.shades[3]}"/>`
                : `<path d="${name === 'LinkedIn' ? 'M3 3h18v18H3zM7.5 10v7M7.5 7v.1M11.5 17v-7M11.5 13c0-4 5-4 5 0v4' : 'M8 6l-6 6 6 6M16 6l6 6-6 6'}" fill="none" stroke="${this.c.shades[3]}" stroke-width="2"/>`;
              this.body += `<g class="${cls}"><svg x="${x}" y="${y}" width="${size}" height="${size}" viewBox="0 0 24 24">${g}</svg></g>`;
            }
            title(word, cmd) {
              this.rect(32, 30, 14, 14, this.c.shades[3]);
              this.text(56, 44, word, { size: 22, weight: 700 });
              this.text(56 + word.length * 13.2 + 16, 44, cmd, { size: 16, fill: this.c.dim });
            }
            sampleLabel() { if (data.sample) this.text(this.w - 28, 44, 'Sample data', { size: 15, fill: this.c.dim, anchor: 'end' }); }
            async svg() {
              let face = '';
              for (const [weight, set] of Object.entries(this.chars)) {
                if (!set.size) continue;
                const sub = await subsetFont(fonts[weight], [...set].join(''), { targetFormat: 'woff2' });
                face += `@font-face{font-family:J;font-weight:${weight};src:url(data:font/woff2;base64,${sub.toString('base64')}) format('woff2')}`;
              }
              return `<svg xmlns="http://www.w3.org/2000/svg" width="${this.w}" height="${this.h}" viewBox="0 0 ${this.w} ${this.h}" role="img" aria-label="${esc(this.label)}">
          <style>${face}text{font-family:J,monospace}.off{opacity:0}${[...this.css.values()].join('')}@media (prefers-reduced-motion:reduce){*{animation:none!important}}</style>
          <rect x="1" y="1" width="${this.w - 2}" height="${this.h - 2}" rx="16" fill="${this.c.card}" stroke="${this.c.border}" stroke-width="2"/>${this.body}</svg>`;
            }
          }

          const mix = (a, b, t) => '#' + [1, 3, 5].map(i => Math.round(parseInt(a.slice(i, i + 2), 16) * (1 - t) + parseInt(b.slice(i, i + 2), 16) * t).toString(16).padStart(2, '0')).join('');

          // 40x40 levels: 0 = background, 1..7 = shade
          async function portrait(mode) {
            const src = [cfg.photo, 'profile/data/avatar'].find(p => p && existsSync(p));
            const N = 40;
            if (!src) return Array.from({ length: N * N }, (_, i) => {
              const x = i % N, y = Math.floor(i / N);
              const head = (x - 19.5) ** 2 + (y - 15) ** 2 < 90, body = ((x - 19.5) / 16) ** 2 + ((y - 41) / 14) ** 2 < 1;
              return head || body ? 4 : 0;
            });
            const { data: px } = await sharp(src).rotate().flatten({ background: '#ffffff' })
              .resize(N, N, { fit: 'cover', position: sharp.strategy.attention }).toColourspace('srgb').raw().toBuffer({ resolveWithObject: true });
            const rgb = i => [px[i * 3], px[i * 3 + 1], px[i * 3 + 2]];
            const corners = [0, N - 1].map(rgb);
            const isBg = i => corners.some(c => Math.hypot(...rgb(i).map((v, k) => v - c[k])) < 38);
            // flood fill from the top and sides so light patches inside the face are kept
            const bg = new Set(), queue = [];
            for (let k = 0; k < N; k++) queue.push(k, k * N, k * N + N - 1);
            while (queue.length) {
              const i = queue.pop();
              if (bg.has(i) || !isBg(i)) continue;
              bg.add(i);
              const x = i % N;
              if (x > 0) queue.push(i - 1);
              if (x < N - 1) queue.push(i + 1);
              if (i >= N) queue.push(i - N);
              if (i < N * (N - 1)) queue.push(i + N);
            }
            const lum = i => { const [r, g, b] = rgb(i); return .299 * r + .587 * g + .114 * b; };
            const fg = [...Array(N * N).keys()].filter(i => !bg.has(i)).map(lum).sort((a, b) => a - b);
            const lo = fg[Math.floor(fg.length * .03)] ?? 0, hi = fg[Math.floor(fg.length * .97)] ?? 255;
            return [...Array(N * N).keys()].map(i => {
              if (bg.has(i)) return 0;
              const v = Math.max(0, Math.min(1, (lum(i) - lo) / (hi - lo || 1)));
              return 1 + Math.round((mode === 'dark' ? v : 1 - v) * 6);
            });
          }

          const GLYPHS = Object.fromEntries(Object.entries({
            A:'0E11111F111111',B:'1E11111E11111E',C:'0E11101010110E',D:'1E11111111111E',E:'1F10101E10101F',F:'1F10101E101010',G:'0E11101711110F',
            H:'1111111F111111',I:'1F04040404041F',J:'0702020202120C',K:'11121418141211',L:'1010101010101F',M:'111B1515111111',N:'11111915131111',
            O:'0E11111111110E',P:'1E11111E101010',Q:'0E11111115120D',R:'1E11111E141211',S:'0F10100E01011E',T:'1F040404040404',U:'1111111111110E',
            V:'11111111110A04',W:'1111111515150A',X:'11110A040A1111',Y:'11110A04040404',Z:'1F01020408101F',' ':'00000000000000','-':'0000001F000000'
          }).map(([k, v]) => [k, v.match(/../g).map(h => parseInt(h, 16))]));

          async function header(mode) {
            const k = new Card(1280, 420, mode, `${cfg.name}, ${cfg.role}, ${cfg.location}`, 13);
            const s = k.c.shades, ramp = [0, 1, 2, 3, 4, 5, 6].map(i => { const t = i / 6 * 3, n = Math.min(2, Math.floor(t)); return mix(s[n + 1], s[n + 2], t - n); });
            (await portrait(mode)).forEach((v, i) => {
              const x = i % 40, y = Math.floor(i / 40);
              k.rect(40 + x * 9, 30 + y * 9, 8, 8, v ? ramp[v - 1] : s[0], v ? k.at(.1 + (x + y) * .035) : '');
            });
            const name = [...cfg.name.toUpperCase()].filter(ch => GLYPHS[ch]).slice(0, 8);
            const cols = name.length * 6 + 1, cell = Math.min(22, Math.floor(790 / cols)), x0 = 440, y0 = 50;
            for (let x = 0; x < cols; x++) for (let y = 0; y < 9; y++) {
              const gx = x - 1, gy = y - 1, glyph = gx >= 0 && name[Math.floor(gx / 6)];
              const on = glyph && gx % 6 < 5 && gy >= 0 && gy < 7 && (GLYPHS[glyph][gy] >> (4 - gx % 6)) & 1;
              const px = x0 + x * cell, py = y0 + y * cell;
              k.rect(px, py, cell - 3, cell - 3, on ? s[3] : s[0]);
              // random contribution-graph cover that clears column by column
              const key = `rv${x}`, p = ((1.6 + x * .06) / k.T * 100).toFixed(2), q = ((1.9 + x * .06) / k.T * 100).toFixed(2);
              k.css.set(key, `@keyframes ${key}{0%,${p}%{opacity:1}${q}%,95%{opacity:0}100%{opacity:1}}.${key}{animation:${key} ${k.T}s infinite both}`);
              k.rect(px, py, cell - 3, cell - 3, s[parseInt(hash(`${x},${y}`).slice(0, 2), 16) % 4], `off ${key}`);
              if (on) {
                const sw = `sw${x}`, a = (4.6 + x * .04) / k.T * 100;
                k.css.set(sw, `@keyframes ${sw}{0%,${a.toFixed(2)}%,${(a + 5).toFixed(2)}%,100%{opacity:0}${(a + 2).toFixed(2)}%{opacity:.6}}.${sw}{animation:${sw} ${k.T}s infinite}`);
                k.rect(px, py, cell - 3, cell - 3, '#ffffff', `off ${sw}`);
              }
            }
            const ty = y0 + 9 * cell + 48;
            k.text(x0, ty, fit(cfg.role, 63), { size: 21, weight: 700, cls: k.at(3.4, 'fade') });
            k.rect(x0, ty + 24, 11, 11, s[3], k.at(3.8));
            k.text(x0 + 22, ty + 35, cfg.location, { size: 18, fill: k.c.dim, cls: k.at(3.8, 'fade') });
            return k;
          }

          function about(mode) {
            const list = cfg.about, k = new Card(1280, 100 + list.length * 40, mode, 'About: ' + list.map(a => `${a.message} (${a.date})`).join('; '));
            k.title('about', 'git log --graph');
            list.forEach((a, i) => {
              const y = 92 + i * 40, t = .4 + i * .55, cls = k.at(t, 'fade');
              if (i < list.length - 1) k.rect(39, y, 4, 40, k.c.shades[3], k.at(t + .25, 'fade'));
              k.rect(34, y - 13, 14, 14, i ? k.c.shades[3] : k.c.card, k.at(t), i ? '' : `stroke="${k.c.shades[3]}" stroke-width="3"`);
              k.text(70, y, hash(a.message).slice(0, 7), { size: 18, fill: k.c.dim, cls });
              let x = 166;
              if (!i) { k.text(x, y, '(HEAD -> main)', { size: 18, weight: 700, fill: k.c.shades[3], cls }); x += 165; }
              k.text(x, y, fit(a.message, 76), { size: 18, cls });
              k.text(1248, y, a.date, { size: 16, fill: k.c.dim, anchor: 'end', cls });
            });
            return k;
          }

          function stack(mode) {
            const list = cfg.stack.slice(0, 16), rows = Math.ceil(list.length / 8);
            const k = new Card(1280, 80 + rows * 136, mode, 'Stack: ' + list.join(', '));
            k.title('stack', `ls ~/stack | wc -l  ${list.length}`);
            list.forEach((name, i) => {
              const x = 40 + (i % 8) * 151, y = 74 + Math.floor(i / 8) * 136, cls = k.at(.4 + i * .18, 'flip');
              k.rect(x, y, 143, 124, k.c.shades[0], cls, 'fill-opacity=".6"');
              k.icon(name, x + 49, y + 24, 44, cls);
              k.text(x + 71.5, y + 103, name, { size: 16, weight: 700, anchor: 'middle', cls });
            });
            return k;
          }

          function stats(mode) {
            const list = [['commits', data.commits], ['PRs', data.prs], ['issues', data.issues], ['stars', data.stars], ['repos', data.repos]];
            const k = new Card(630, 400, mode, 'Stats: ' + list.map(([n, v]) => `${v} ${n}`).join(', ') + (data.sample ? ' (sample data)' : ''));
            k.title('stats', 'commits: past year');
            const max = Math.log1p(Math.max(1, ...list.map(l => l[1])));
            list.forEach(([name, v], i) => {
              const x = 48 + i * 112, blocks = v ? Math.max(1, Math.round(Math.log1p(v) / max * 9)) : 0;
              for (let b = 0; b < blocks; b++) k.rect(x, 330 - b * 25, 86, 21, k.c.shades[Math.min(4, 1 + Math.floor(b / 2.5))], k.at(.3 + i * .25 + b * .13, 'drop'));
              k.text(x + 43, 340 - blocks * 25, v, { size: 24, weight: 700, anchor: 'middle', cls: k.at(.6 + i * .25 + blocks * .13, 'fade') });
              k.text(x + 43, 372, name, { size: 16, fill: k.c.dim, anchor: 'middle' });
            });
            k.sampleLabel();
            return k;
          }

          function languages(mode) {
            const all = Object.entries(data.languages).sort((a, b) => b[1] - a[1]);
            const list = all.slice(0, 5), other = all.slice(5).reduce((a, l) => a + l[1], 0);
            if (other) list.push(['Other', other]);
            const sum = list.reduce((a, l) => a + l[1], 0) || 1;
            // largest remainder, so the squares always total 100
            const pct = list.map(([name, v]) => ({ name, n: Math.floor(v / sum * 100), r: v / sum * 100 % 1 }));
            [...pct].sort((a, b) => b.r - a.r).slice(0, list.length ? 100 - pct.reduce((a, p) => a + p.n, 0) : 0).forEach(p => p.n++);
            const k = new Card(630, 400, mode, 'Languages: ' + pct.map(p => `${p.name} ${p.n}%`).join(', ') + (data.sample ? ' (sample data)' : ''));
            k.title('languages', '1 square = 1%');
            const s = k.c.shades, colors = [s[4], s[3], s[2], s[1], k.c.text, k.c.dim];
            const cells = pct.flatMap((p, i) => Array(p.n).fill(colors[i]));
            for (let i = 0; i < 100; i++) {
              const x = 34 + (i % 10) * 29, y = 74 + Math.floor(i / 10) * 29;
              k.rect(x, y, 25, 25, s[0]);
              if (cells[i]) k.rect(x, y, 25, 25, cells[i], k.at(.4 + i * .04));
            }
            pct.forEach((p, i) => {
              const y = 100 + i * 42, cls = k.at(1 + i * .4, 'fade');
              k.rect(354, y - 15, 16, 16, colors[i], cls);
              k.text(382, y, fit(p.name, 13), { size: 18, cls });
              k.text(594, y, p.n + '%', { size: 18, weight: 700, anchor: 'end', cls });
            });
            k.sampleLabel();
            return k;
          }

          function streaks() {
            let best = [], run = [];
            for (const d of data.days) { run = d.count ? [...run, d] : []; if (run.length > best.length) best = run; }
            const days = [...data.days];
            if (days.at(-1)?.count === 0) days.pop(); // today isn't over yet
            let i = days.length; while (i > 0 && days[i - 1].count) i--;
            return { best, current: days.slice(i) };
          }
          const nice = d => new Date(d + 'T00:00:00Z').toLocaleDateString('en-GB', { day: 'numeric', month: 'short', year: 'numeric', timeZone: 'UTC' });
          const span = r => r.length ? `${nice(r[0].date)} - ${nice(r.at(-1).date)}` : 'no active streak';

          function streak(mode) {
            const { best, current } = streaks();
            const k = new Card(1280, 300, mode, `${data.total} contributions in the past year, current streak ${current.length} days, longest ${best.length} days${data.sample ? ' (sample data)' : ''}`, 14);
            k.title('streak', 'past year');
            const offset = data.days.length ? new Date(data.days[0].date + 'T00:00:00Z').getUTCDay() : 0;
            const max = Math.max(1, ...data.days.map(d => d.count)), inBest = new Map(best.map((d, i) => [d.date, i]));
            data.days.forEach((d, i) => {
              const n = i + offset, col = Math.floor(n / 7), row = n % 7, x = 32 + col * 16.5, y = 100 + row * 16.5;
              k.rect(x, y, 13, 13, k.c.shades[d.count ? Math.ceil(d.count / max * 4) : 0], k.at(.2 + (col + row) * .045));
              if (inBest.has(d.date)) k.rect(x, y, 13, 13, k.c.shades[4], k.at(3.6 + inBest.get(d.date) * Math.min(.25, 5 / best.length)), `stroke="${k.c.text}" stroke-width="1.5"`);
            });
            [[data.total, 'total contributions', 'past 12 months'], [current.length, 'current streak (days)', span(current)], [best.length, 'longest streak (days)', span(best)]]
              .forEach(([v, name, sub], i) => {
                const y = 90 + i * 72, cls = k.at(2.4 + i * .4, 'fade');
                k.text(944, y, v, { size: 30, weight: 700, fill: k.c.shades[3], cls });
                k.text(1032, y - 12, name, { size: 16, weight: 700, cls });
                k.text(944, y + 24, sub, { size: 14, fill: k.c.dim, cls });
              });
            k.sampleLabel();
            return k;
          }

          function heading(mode, count) {
            const k = new Card(1280, 74, mode, 'Projects');
            k.title('projects', `ls ~/projects  ${count}`);
            return k;
          }

          function project(mode, p) {
            const k = new Card(630, 260, mode, `${p.name}: ${p.description}`);
            k.rect(32, 36, 14, 14, k.c.shades[3], k.at(.3));
            k.text(58, 51, fit(p.name, 33), { size: 25, weight: 700, cls: k.at(.4, 'fade') });
            const lines = [''];
            for (const w of (p.description || 'No description yet.').split(/\s+/)) {
              if ((lines.at(-1) + ' ' + w).trim().length > 50) lines.push('');
              lines[lines.length - 1] = (lines.at(-1) + ' ' + w).trim();
            }
            lines.slice(0, 3).forEach((l, i) => k.text(32, 100 + i * 29, fit(i === 2 && lines.length > 3 ? l + '…' : l, 50), { size: 18, fill: k.c.dim, cls: k.at(.8 + i * .25, 'fade') }));
            let x = 32;
            if (p.language) { k.rect(x, 206, 14, 14, k.c.shades[3], k.at(1.7)); k.text(x + 22, 219, p.language, { size: 16, cls: k.at(1.7, 'fade') }); x += 46 + p.language.length * 9.6; }
            (p.tags ?? []).slice(0, 3).forEach((tag, i) => {
              const t = fit(tag, 14), w = t.length * 9 + 22;
              if (x + w > 600) return;
              k.rect(x, 198, w, 32, k.c.shades[0], k.at(2 + i * .2)); k.text(x + 11, 219, t, { size: 15, cls: k.at(2 + i * .2, 'fade') }); x += w + 10;
            });
            return k;
          }

          function link(mode, l) {
            const k = new Card(300, 84, mode, l.label, 10);
            const x = 150 - (44 + l.label.length * 12) / 2;
            k.icon(l.label, x, 27, 30, k.at(.3));
            k.text(x + 44, 49, l.label, { size: 20, weight: 700, cls: k.at(.6, 'fade') });
            return k;
          }

          function footer(mode) {
            const k = new Card(1280, 130, mode, 'git push origin main. Everything up-to-date', 10);
            k.text(32, 48, '$ git push origin main', { size: 20, weight: 700, cls: k.at(.2, 'fade') });
            for (let i = 0; i < 60; i++) {
              k.rect(32 + i * 20.3, 66, 16, 16, k.c.shades[0]);
              k.rect(32 + i * 20.3, 66, 16, 16, k.c.shades[1 + Math.floor(i / 15)], k.at(.8 + i * .05));
            }
            k.text(32, 112, 'Everything up-to-date', { size: 18, fill: k.c.dim, cls: k.at(4.2, 'fade') });
            return k;
          }

          await mkdir('profile/cards', { recursive: true });
          async function draw(name, make) {
            let label;
            for (const mode of ['light', 'dark']) {
              const card = await make(mode); label = card.label;
              await writeFile(`profile/cards/${name}-${mode}.svg`, await card.svg());
            }
            return label;
          }
          const pic = (name, alt, width) => `<picture><source media="(prefers-color-scheme: dark)" srcset="profile/cards/${name}-dark.svg"><img src="profile/cards/${name}-light.svg" width="${width}" alt="${esc(alt)}"></picture>`;
          const wrap = (url, inner) => `<a href="${esc(url)}">${inner}</a>`;
          const out = [];
          const full = async (name, make) => out.push(`<p align="center">${pic(name, await draw(name, make), '100%')}</p>`);

          await full('header', header);
          await full('about', about);
          await full('stack', stack);
          out.push(`<p align="center">${pic('stats', await draw('stats', stats), '49%')} ${pic('languages', await draw('languages', languages), '49%')}</p>`);
          await full('streak', streak);
          const projects = (cfg.projects.length ? cfg.projects : data.featured).slice(0, 4);
          if (projects.length) {
            await full('projects', m => heading(m, projects.length));
            const cards = [];
            for (const [i, p] of projects.entries()) cards.push(wrap(p.url ?? p.link, pic(`project-${i + 1}`, await draw(`project-${i + 1}`, m => project(m, p)), '49%')));
            out.push(`<p align="center">${cards.join('\n')}</p>`);
          }
          const buttons = [];
          for (const [i, l] of cfg.links.slice(0, 4).entries()) buttons.push(wrap(l.url, pic(`link-${i + 1}`, await draw(`link-${i + 1}`, m => link(m, l)), '23%')));
          out.push(`<p align="center">${buttons.join('\n')}</p>`);
          await full('footer', footer);
          await writeFile('README.md', out.join('\n\n') + '\n');
          console.log(`Rendered cards and README.md${data.sample ? ' (sample data)' : ''}`);
          END_OF_FILE

      - run: npm install
      - run: node profile/fetch.mjs
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      - run: node profile/render.mjs
      - name: Commit if changed
        run: |
          git add README.md profile/cards
          git diff --cached --quiet && exit 0
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git commit -m "Update profile cards"
          git push
