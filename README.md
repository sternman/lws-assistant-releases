# Last War assistant: install files

Made by **TundraForce** (that's my name in Last War).

This repository only holds the install files for the Last War assistant add-on for GL.iNet routers. The source is kept elsewhere.

## Compatible routers

| Router | Model | Status | Buy |
|---|---|---|---|
| GL.iNet Flint 2 | GL-MT6000 | Supported | [Amazon.com (USA)](https://www.amazon.com/s?k=GL.iNet+Flint+2+GL-MT6000) · [Amazon.ca (Canada)](https://www.amazon.ca/s?k=GL.iNet+Flint+2+GL-MT6000) |

Only the routers listed here are supported. More will be added once they've been tested.

## What it does

The add-on runs on your router. It reads Last War's own network traffic while you play on a device connected to the router, and shows your accounts on a page on the router. If you agree, it sends alliance records to the alliance's service. The page tells you exactly what is sent before you agree, and you can stop it at any time.

It is not made by, or affiliated with, the game's publisher. It is provided "as is".

## How it works

```mermaid
flowchart LR
    subgraph home["Your home"]
        phone["📱 Your phone or PC<br/>playing Last War<br/>on the router's Wi-Fi"]
        subgraph box["GL.iNet router + the add-on"]
            capture["Capture<br/>sees only Last War's traffic"]
            decoder["Decoder<br/>turns it into readable records"]
            db[("Your data<br/>stays on the router")]
            page["Your page<br/>http://router:5298<br/>password protected"]
            fwd["Alliance sender<br/>only if you agree"]
            backup["Nightly backup<br/>encrypted on the router"]
            updater["Daily update check"]
        end
    end
    game["Last War servers"]
    service["Alliance service<br/>alliance records + portal"]
    portal["Alliance portal<br/>for the people your alliance chooses"]
    storage[("Cloud storage<br/>encrypted backups")]
    releases["Releases<br/>(this repository)"]

    phone <-->|"game traffic, unchanged"| game
    phone -.->|"passes through"| capture
    capture --> decoder --> db --> page
    phone -->|"you open your page"| page
    db --> fwd -->|"alliance records only"| service --> portal
    db --> backup
    backup -->|"asks for a one-time upload link"| service
    backup -->|"uploads the encrypted file"| storage
    updater -->|"signed releases"| releases
```

- **On your router:** the add-on reads Last War's own traffic as it passes through, never the game itself. It turns that traffic into your accounts, troops, buildings, timers and events, and keeps them on the router. Your page shows them, and only your password opens it.
- **Your alliance:** if you agree, the router sends alliance records (members, donations, kills, events) to the alliance service. There, the people your alliance chooses see the whole alliance. The page shows exactly what is sent before you agree, and you can stop it at any time.
- **Backups:** every night the router encrypts a backup of its data. The key is locked with your page's password, so the files can only be opened with that password. The alliance service hands out a one-time upload link, and never sees your data or your key. After a firmware update with **Keep settings** ticked, the add-on reinstalls itself and restores the last backup.
- **Updates:** once a day the router checks this repository for a new version. It installs only releases signed with the release key. If a new version doesn't start properly, it goes back to the one it had.

## Installing

1. Download the newest `lws-assistant_<version>_aarch64_cortex-a53.ipk` from [Releases](../../releases).
2. Open the router's admin page, go to **Applications → Plug-ins** (or LuCI's **System → Software**), choose **Upload Package**, and pick the file.
3. When it finishes, open `http://<router address>:5298`, read the agreement, and set a password for the page.

## Updates

Once installed, the router checks for a new version once a day and updates itself. Every release is signed, and the router checks the signature before installing. If a new version doesn't start properly, the router goes back to the version it had, by itself. The router's page shows which version is running and how the last check went.

## Removing

Remove `lws-assistant` from the same Software page. The router's settings are put back the way they were. Your data on the router stays unless you delete it.
