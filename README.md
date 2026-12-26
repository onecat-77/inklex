# InkLex

English vocabulary lookup, highlighting, word cards, and learning workflows for Obsidian.

The Community plugin provides **InkLex Free**. Free can be used without purchasing InkLex Pro and is not a time-limited trial.

## Free features

- English word and sentence lookup
- Word cards and word books
- Markdown vocabulary highlighting
- Hover review of word cards
- AI-assisted definitions, early previews of meanings on supported services, and card filling
- Patterns, collocations, and ordinary contexts
- Mastery tracking
- Word and sentence pronunciation
- Optional automatic pronunciation when lookup results or hover cards open
- User-configured online dictionary results and lookup-source ordering
- A configurable InkLex vocabulary folder location inside your Vault
- CSV and Markdown table import, plus CSV export of all words, one word book, or selected cards
- Complete InkLex vocabulary and learning-data backup, import, export, and confirmed restore

AI-assisted features require you to configure an AI service. Available pronunciation depends on your device and pronunciation settings.

## InkLex Pro and payments

InkLex Pro is an **optional paid upgrade**, provided separately from the Community Free edition. It adds advanced lexical analysis, AI word formation, structured study, practice and review, Markdown article practice, source-backed context learning, customized reading, and desktop import of your own MDX/MDD dictionaries. Dictionary files are not included.

InkLex Free can be used without purchasing InkLex Pro. Some third-party AI services you configure may separately require their own account or payment.

To switch to Pro, let your Vault finish syncing, back up your vocabulary, and disable Free. Keep its settings and vocabulary folder in place when you first enable Pro. Check that Pro uses the same vocabulary folder, especially if you configured Pro before. You do not need to reimport your cards. The two plugins update separately.

## Source code

InkLex is closed-source, proprietary software. This public repository contains Community listing materials and release assets; release binaries are attached to GitHub Releases rather than stored on the default branch.

The source used to build the Community Free release is maintained in a separate private repository and is made available to the Obsidian Community review system through its official GitHub App for source and build verification.

Use of InkLex is governed by [LICENSE](LICENSE). Third-party attribution and license references are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Third-party data

InkLex Free includes lexical evidence derived from **Open English WordNet 2025**, which is based on **Princeton WordNet**. Attribution and applicable license information are provided in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Network use

- **AI features:** When you configure and use an AI feature, InkLex sends the data needed for that request directly to your chosen AI service. Depending on the feature, this can include the queried word or sentence, the relevant prompt and reading context, and lexical evidence or source labels when required. Your API key authenticates requests to that service; it is not sent to an InkLex server.
- **AI connection test:** The Settings connection test sends a small test request to the AI endpoint you configured.
- **Online dictionaries:** InkLex does not supply a default dictionary endpoint. When you configure and use a compatible online dictionary interface, the queried word or text is sent directly to that address. The provider can receive the query and normal network request information. Results are for viewing only and cannot be collected into word cards.
- **Online pronunciation:** If you configure an HTTP(S) audio URL template, InkLex can send the current word, phrase, or English sentence to that endpoint for audio, according to your pronunciation preference and fallback settings. This also applies when an optional automatic-pronunciation switch is enabled; both switches are off by default. The provider can receive the spoken text and normal network request information. Your endpoint must support the requested text.
- **System pronunciation:** System speech services are controlled by your device and operating system.
- **Free licensing:** InkLex Free does not connect to the InkLex License Server and does not require an InkLex License Key.

External support links open their destination when you choose to follow them.

## External file access

The InkLex vocabulary folder location can be changed to another ordinary folder inside the current Vault. Move the existing folder yourself, then select its new location in Settings; this setting does not move or merge existing files.

InkLex Free does not provide local MDX/MDD dictionary access. When you explicitly choose a CSV or Markdown import file, InkLex reads that selected file to import vocabulary. The selected file may be outside your Vault. CSV export uses the save or share destination you choose. Personal notes are excluded unless you select them. Use a full backup to preserve attachments and learning history.

On desktop, automatic backups write InkLex vocabulary and learning data to the operating system's application-data directory outside the Vault. Mobile backups use device-local storage. These backups do not sync with the Vault. The system may clear mobile backups, so export important copies.

Backup import reads the file you select. Backup export uses the system save or share interface for the destination you choose. Restoring a backup requires explicit confirmation and replaces the InkLex vocabulary and learning data covered by that backup.

## Privacy

InkLex has no client-side telemetry or hidden usage analytics. It does not upload your vocabulary library or notes for telemetry. Network requests occur only for the disclosed user-triggered or configured features; AI requests may include the relevant content described above.

Free Settings includes a fixed introduction to InkLex Pro. This is the plugin's own product upgrade information, not dynamic third-party advertising.

## Installation

When InkLex is available in the Obsidian Community directory:

1. Open **Settings → Community plugins → Browse**.
2. Search for **InkLex**.
3. Select **Install**, then **Enable**.

## Support

- Author: **OneCat**
- Xiaohongshu: **一猫七七** · ID: **onecat77** · [Profile](https://xhslink.cn/o/3mXd5G6AAdB)
- Email: [onecat77@163.com](mailto:onecat77@163.com)
- Technical issues: GitHub Issues on this repository.

Please do not include API keys, license keys, or private notes in public issue reports.
