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

## Installing

1. Download the newest `lws-assistant_<version>_aarch64_cortex-a53.ipk` from [Releases](../../releases).
2. Open the router's admin page, go to **Applications → Plug-ins** (or LuCI's **System → Software**), choose **Upload Package**, and pick the file.
3. When it finishes, open `http://<router address>:5298`, read the agreement, and set a password for the page.

## Updates

Once installed, the router checks for a new version once a day and updates itself. Every release is signed, and the router checks the signature before installing. If a new version doesn't start properly, the router goes back to the version it had, by itself. The router's page shows which version is running and how the last check went.

## Removing

Remove `lws-assistant` from the same Software page. The router's settings are put back the way they were. Your data on the router stays unless you delete it.
