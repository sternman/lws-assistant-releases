# Last War assistant: install files

This repository only holds the install files for the Last War assistant add-on for the **GL.iNet Flint 2** router. The source is kept elsewhere.

No release has been published yet. The first one will come with signed automatic updates.

## What it does

The add-on runs on your Flint 2. It reads Last War's own network traffic while you play on a device connected to the router, and shows your accounts on a page on the router. If you agree, it sends alliance records to the alliance's service. The page tells you exactly what is sent before you agree, and you can stop it at any time.

It is not made by, or affiliated with, the game's publisher. It is provided "as is".

## Installing

1. Download the newest `lws-assistant_<version>_aarch64_cortex-a53.ipk` from [Releases](../../releases).
2. Open the router's admin page, go to **Applications → Plug-ins** (or LuCI's **System → Software**), choose **Upload Package**, and pick the file.
3. When it finishes, open `http://<router address>:5298`, read the agreement, and set a password for the page.

## Removing

Remove `lws-assistant` from the same Software page. The router's settings are put back the way they were.
