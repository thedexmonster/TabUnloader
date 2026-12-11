# Tab Unloader updates

Public HTTPS update hosting for the personally distributed Firefox extension with ID `tab-unloader@local.firefox`.

- Update feed: https://thedexmonster.github.io/TabUnloader/updates.json
- Mozilla-signed version 0.1.8: https://thedexmonster.github.io/TabUnloader/releases/Tab-Unloader-0.1.8-signed.xpi
- Signed-file SHA-256: `5492543decf0d81cf99561c31fc205b8c207968dc03e9458e68e06607ecb5cbc`

Install the signed XPI once through Firefox's Add-ons Manager using Install Add-on From File. Firefox can then obtain published later versions through this feed, according to its add-on update settings. Earlier test copies without this update address cannot discover it themselves.

This repository contains only intended update-hosting files and signed releases. Never publish the unsigned Mozilla submission package or calculate an update hash from that unsigned file. Preserve each signed file's exact bytes.

The optional Windows memory helper is installed and updated separately; Firefox's extension updater does not install that companion. Unlisted Mozilla signing does not make these GitHub-hosted downloads private.
