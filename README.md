# Tab Unloader updates

Public HTTPS update hosting for the personally distributed Firefox extension with ID `tab-unloader@local.firefox`.

- Update feed: https://thedexmonster.github.io/TabUnloader/updates.json
- Latest Mozilla-signed version 0.1.9: https://thedexmonster.github.io/TabUnloader/releases/Tab-Unloader-0.1.9-signed.xpi
- Signed-file SHA-256: `b6beafa8aa1fcb0e16d3969dbc7ba49646343af835759156046b48de1efde0c9`

Version 0.1.9 fixes a startup failure where a tab closing during initialization could leave unloading and duplicate-review actions repeating a missing-tab error. Existing signed 0.1.8 installations can check for updates through Firefox's Add-ons Manager. Signed 0.1.8 remains available in the releases folder and feed.

For the first permanent installation, use Firefox's Add-ons Manager and Install Add-on From File. Firefox can then obtain published later versions through this feed, according to its add-on update settings. Earlier test copies without this update address cannot discover it themselves.

This repository contains only intended update-hosting files and signed releases. Preserve each signed file's exact bytes and calculate its update checksum from that signed file. Do not publish unsigned submission packages, reviewer-source archives or local diagnostic receipts.

The optional Windows memory helper is installed and updated separately; Firefox's extension updater does not install that companion. Unlisted Mozilla signing does not make these GitHub-hosted downloads private.
