# Last War assistant: install files

Made by **TundraForce** (that's my name in Last War).

This repository only holds the install files for the Last War assistant add-on for GL.iNet routers. The source is kept elsewhere.

## Compatible routers

| Router | Model | Status | Buy |
|---|---|---|---|
| GL.iNet Flint 2 | GL-MT6000 | Supported | [Amazon.com (USA)](https://www.amazon.com/s?k=GL.iNet+Flint+2+GL-MT6000) · [Amazon.ca (Canada)](https://www.amazon.ca/s?k=GL.iNet+Flint+2+GL-MT6000) |

Only the routers listed here are supported. More will be added once they've been tested.

## How it works

Play Last War the way you always do. The add-on on your router keeps track of your account for you, and puts it all on one page.

```mermaid
flowchart LR
    you["📱 You play Last War<br/>as usual, on your router's Wi-Fi"]
    router["📶 Your router<br/>with the add-on"]
    page["📊 Your own page<br/>timers, troops, events, squads"]
    alliance["🤝 Your alliance<br/>kills, rallies, help"]
    backup["🔒 Nightly backup<br/>encrypted, only you can open it"]
    updates["⬆️ New versions<br/>signed, installed by itself"]

    you --> router --> page
    router -.->|only if you agree| alliance
    router --> backup
    updates --> router
```

### What you get

- **Every timer in one place.** Builders, research, barracks, hospital and titles, with a warning when a builder or barracks sits idle.
- **Know when to spend.** The Arms Race and VS schedule, with the double-points windows marked, and which speed-ups are worth using now.
- **Your army at a glance.** Troops per tier, the hospital, training queues, and a battle log of your fights.
- **Stronger squads.** A squad and gear optimizer that points out the empty or weak priority slots on your main squad.
- **The map, sorted.** Secret tasks, gold zombies, Doom Walkers and bases about to blow from the virus.
- **Season help.** Your season day, the boss, profession progress and the virus rankings.

### For your alliance

If you agree, your router shares alliance records with your alliance's service. The people your alliance chooses then see each member's monster kills, rallies and help, day by day, across everyone who takes part. The page shows exactly what is shared before you agree, and you can stop at any time.

### Safe by design

- **It only watches.** The add-on reads the game's traffic as it passes through your router. It never touches the game, your phone or your account.
- **Your data stays home.** It's kept on your router, behind your own password. Only the alliance records you agree to share, and your encrypted backup, ever leave it.
- **Backups only you can open.** Every night your router makes an encrypted backup, locked with your page's password. If you update the router's firmware (with Keep settings ticked), the add-on comes back by itself with your data.
- **Updates that look after themselves.** Your router checks for a new version once a day. It installs only versions signed by the author. If one doesn't start properly, it goes back to the one that worked.

It is not made by, or affiliated with, the game's publisher. It is provided "as is".

## Installing

1. Download the newest `lws-assistant_<version>_aarch64_cortex-a53.ipk` from [Releases](../../releases).
2. Open the router's admin page, go to **Applications → Plug-ins** (or LuCI's **System → Software**), choose **Upload Package**, and pick the file.
3. When it finishes, open `http://<router address>:5298`, read the agreement, and set a password for the page.

## Updates

Updates install by themselves (see above). Your page shows which version is running and how the last check went.

## Removing

Remove `lws-assistant` from the same Software page. The router's settings are put back the way they were. Your data on the router stays unless you delete it.
