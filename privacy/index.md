---
title: Privacy Policy
lang: en
---

# Privacy Policy — MdEX - MarkdownEx

Effective date: December 3, 2026 · Publisher: LoveMyApp · Contact: [GitHub Issues](https://github.com/ChiNhan-Ng/mdex/issues) · [Tiếng Việt](vi) · [日本語](ja)

## 1. Summary

- MdEX has **no telemetry**, **no account of its own** and no ads. The publisher receives no data from the app.
- **MdEX does not send the content of your files anywhere.** The data MdEX stores is on your PC.
- Reading and writing work offline.

## 2. Network use

MdEX uses the network in only two cases:

1. **Remote images, when you allow them.** Images with an internet address are blocked by default. You can allow them once, always for one file, or for all files in Settings. The image is then loaded from the server that hosts it; like any website, that server can see your IP address, basic browser information and the image address. MdEX does not send your file content to it. You can block images again in Settings.
2. **The Microsoft Store.** Windows and the Microsoft Store check the license, supply the price and handle the "Full version" purchase. The purchase dialog is Microsoft's; MdEX neither receives nor stores payment details and only learns whether you hold a license. Microsoft processes data under its own policies. Updates come through the Microsoft Store. Each time it starts, MdEX asks the Microsoft Store whether a newer version exists; MdEX receives only the new version number and sends no information about you or your files. You can turn this off in Settings → About. When you choose to rate the app, the rating dialog is Microsoft's; MdEX only learns whether you submitted or canceled, not the stars or the text you wrote.

The 15-day trial needs no network or sign-in: MdEX sends nothing to start or track it.

External links you click open in your default browser. For a file from the internet that you have not trusted yet, MdEX loads no remote images and asks before opening a link. MdEX displays content with Microsoft Edge WebView2, a Windows component provided by Microsoft under Microsoft's terms. HTML files you export keep the addresses of remote images, so a browser that opens such a file may load them.

MdEX sends no crash reports or usage statistics and has no updater of its own.

## 3. Data stored on your PC

| Data | Location | Contents |
|---|---|---|
| Settings | The app's private data | Theme, fonts, language, interface size, export options, recent colors, recent comment tags (up to 50, used as suggestions; not recorded from password-protected annotations), the colors you give to tags (the tag is kept as a hash, not as text), your display name for comments if you set one, your custom CSS and its path, your title bar art choice and a reduced copy of the picture you chose for it, when the license notice was last closed, paths of files allowed to load remote images, folders you recently searched in (up to 8), whether the `mdex-cli` command is turned on |
| Recent files | Same | Path, name, last opened, scroll position, last mode, pins |
| Session | Same | Window/pane layout, open files, scroll positions, zoom, the folder and file-name filter last used to search many files. Search terms and results are not stored |
| Backups | Same | Unsaved document content, for recovery after a sudden shutdown; removed when you save or choose "Don't save" |
| **Trial and license** | Same | When the trial started; the latest time the app has seen (so turning the clock back does not extend the trial); the last license check result (for offline use). No payment details |
| Rating invitation and updates | Same | The first day the app ran, the number of days you opened it, how many times you were invited to rate and what you chose; the version number you chose to skip. Kept on your PC only and sent nowhere |
| Comment drafts | Same | Comments and replies you are writing or editing but have not saved, the commented text, and the document path; removed when you save or discard the draft, or after 30 days. For password-protected annotations, drafts stay in memory only |
| Fallback annotations | Same | Annotations for files in folders that cannot be written to |
| Trusted files | Same | For each file from the internet for which you chose "Trust this file": its path and a checksum (SHA-256) of the file and of its annotation file. Can be cleared in Settings → Privacy |
| Annotations that had a password | Same | Path and identifier of documents whose annotations had a password, to warn you if the annotation file is replaced by one without a password. No passwords |
| Matplotlib chart results | Same | The figures and text produced by the code in a `matplotlib` block when you press Run, so that reopening does not run it again (up to 200 MB). The code runs on your PC, in an isolated environment without network. Can be deleted in Settings → Display |
| `mdex-cli` log | Same | For each time another program runs the `mdex-cli` command: the time, the command, the document path, how many operations were applied, skipped and rejected, whether it was a dry run, the exit code, and a short error code if the command failed. No comment content. The latest 500 entries are kept. Can be cleared in Settings → General |
| WebView2 data | Same | Technical data and cache of the display component |
| **`.mdpx` file** | Next to the `.md` file (can be hidden in Settings) | Pinned terms, colors, comments and replies, each writer's display name (if they set one), comment tags, and text excerpts used to find a comment's place again; for changes made through `mdex-cli`, a hash of each operation's identifier and the time it was applied (up to 1,000), so that running the same command again does not add the same item twice |
| Images you paste/drop | An `assets` folder beside the `.md` file (name configurable) | Images you deliberately add |
| Files you save or export | Where you choose | `.md`, PDF, DOCX, HTML |

**About `.mdpx`:** in the default mode the content is encrypted with a key shared by every copy of MdEX, to avoid casual reading or editing and to detect damage. **This is not a security measure**: anyone with MdEX can open it. You can set a password for an individual file; MdEX does not store that password in readable form and cannot recover it. Sending someone both the `.md` and the `.mdpx` shares your annotations.

**About the display name:** if you set a "Display name in comments", that name is written to the `.mdpx` file on your computer, in each comment and reply you write, and goes with the file when you share it. MdEX does not take your Windows account name, does not verify this name and does not send it anywhere. Changing or removing the name does not change what you already wrote.

**About `mdex-cli`:** MdEX includes a command, `mdex-cli`, that lets other programs on your PC read the comments and pinned terms of a document and add comments and replies. **It is off until you turn it on** in Settings → General. While it is on, any program running under your Windows account can read that content, together with the text excerpts and position of each comment, and can add comments; such a program may send what it reads elsewhere, under its own terms, not MdEX's. `mdex-cli` itself does not use the network and never changes your `.md` file. Items it adds carry the author name the calling program supplies, which MdEX does not verify. It does not work on password-protected annotations.

MdEX does not write to a `.md` file unless you save or turn on autosave. The end of the trial removes no annotation or file; existing annotations stay viewable.

## 4. Sharing

The publisher holds no data of yours to share or sell. Third parties are involved only as described in section 2: servers of images you allow, and Microsoft. Microsoft may give the publisher aggregated Store figures (installs, purchases) under Microsoft's policies; those do not come from MdEX's code.

## 5. Seeing and deleting data

- Remove items from the recent list; clear recent comment tags and recently searched folders (Settings → Privacy); delete comments and highlighted terms in the app (after the trial, changing or deleting annotations in the app needs the Full version). Without buying, you can still delete all annotations of a file by deleting its `.mdpx` file (you may need to show hidden files). You can also clear the `mdex-cli` log and turn the command off (Settings → General).
- **Uninstall MdEX** (Windows → Apps): Windows removes the app's private data, including unsaved backups and fallback annotations. Your files, images, exports and `.mdpx` files beside documents stay.
- Purchases: managed in your Microsoft account.

## 6. Children

The publisher collects no personal data from anyone through the app, including children.

## 7. Changes

If data handling changes, this policy is updated before that version is released, with a new effective date.

## 8. Contact

LoveMyApp · [https://github.com/ChiNhan-Ng/mdex/issues](https://github.com/ChiNhan-Ng/mdex/issues) (public; do not post personal information there)
