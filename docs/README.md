# Maintaining this profile

This folder is a GitHub **profile repository**. GitHub shows its root `README.md` on your profile page only when the repository name is exactly your GitHub username.

## 1. Fill in the placeholders

| Placeholder | Where it appears | Example |
| --- | --- | --- |
| `YOUR_NAME` | `README.md`, `assets/hero/hero-banner.svg` (one `<text>` line) | `Jane Doe` |
| `YOUR_USERNAME` | `README.md` (stats cards, GitHub links) | `janedoe` |
| `YOUR_LINKEDIN_URL` | `README.md` | `https://www.linkedin.com/in/janedoe` |
| `YOUR_EMAIL` | `README.md` | `jane@example.com` |
| `YOUR_WEBSITE` | `README.md` | `https://janedoe.dev` |

PowerShell, run from this folder (edit the values on the right first):

```powershell
$map = @{
  'YOUR_NAME'         = 'Jane Doe'
  'YOUR_USERNAME'     = 'janedoe'
  'YOUR_LINKEDIN_URL' = 'https://www.linkedin.com/in/janedoe'
  'YOUR_EMAIL'        = 'jane@example.com'
  'YOUR_WEBSITE'      = 'https://janedoe.dev'
}
foreach ($f in 'README.md', 'assets\hero\hero-banner.svg') {
  $text = Get-Content $f -Raw
  foreach ($k in $map.Keys) { $text = $text.Replace($k, $map[$k]) }
  Set-Content $f $text -NoNewline -Encoding utf8
}
```

`YOUR_NAME` is drawn inside the hero SVG at a fixed size. Names up to about 22 characters fit; for longer names lower `font-size` on the `.name` class in `hero-banner.svg`.

If you have no website, delete its badge in the hero and its line in **Connect**.

## 2. Publish

```powershell
git init -b main
git add .
git commit -m "Add profile README"
git remote add origin https://github.com/RKP789/RKP789.git
git push -u origin main
```

Create the repository on GitHub first: **New repository**, name it exactly your username, keep it **Public**, and do not add a README there.

## 3. Stats and contribution snake

- The stats and streak cards only count what GitHub shows publicly. To include private work, turn on **Settings → Public profile → Contributions & activity → Include private contributions on my profile**.
- The animated contribution graph is generated in this repository by `.github/workflows/snake.yml` (Platane/snk), not by a third-party server. It writes `snake-dark.svg` to an `output` branch. That image is missing until the workflow has run once: after the first push, open **Actions → Contribution snake → Run workflow**. It then refreshes daily.
- If Actions are disabled, enable them under **Settings → Actions → General**, and allow **Read and write permissions** for the workflow token.

## 4. Featured repositories

The VayuView platform is private company work, so the README describes it without a repository link. When you have public repositories to show, uncomment the `PUBLIC REPOS` block in `README.md` and replace `REPO_ONE` / `REPO_TWO` with real repository names. The pin cards use the same theme colors as the stats dashboard.

## 5. Theme

| Role | Hex |
| --- | --- |
| Background | `05060F` / `0B1026` |
| Cyan accent | `22D3EE` |
| Violet accent | `8B5CF6` |
| Electric blue | `3B82F6` |
| Text | `C7D2FE` |

Stats cards take these as URL parameters (`bg_color`, `title_color`, `icon_color`, `text_color`). Change them in one place by searching the README for the hex value.

## 6. Assets

| File | Purpose |
| --- | --- |
| `assets/hero/hero-banner.svg` | Animated hero: wireframe sphere, orbit, grid floor, particles |
| `assets/animations/data-pipeline.svg` | Animated sensor-to-dashboard pipeline |
| `assets/animations/neural-net.svg` | Animated network for "Currently exploring" |
| `assets/illustrations/terminal.svg` | Animated terminal workstation |
| `assets/illustrations/build-cards.svg` | "What I build" cards |
| `assets/separators/divider.svg` | Section divider |
| `assets/separators/footer-wave.svg` | Footer |

All SVGs are self-contained: no scripts, no external fonts, images or links. GitHub serves README images through its image proxy, which strips scripts and blocks external resources, but keeps SVG `<animate>` and CSS `@keyframes` animations running.
