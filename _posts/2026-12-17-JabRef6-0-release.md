---
title: ❄️🎄 JabRef 6.0 Release 🎄❄️
tags: [release]
date: 2026-12-17
---

Happy holidays from the JabRef team! We have an early Christmas present for you: JabRef 6.0! 

After more than two years of development, we are very proud to finally announce this release, which is a very special one to us. 
Blood, sweat and tears were shed to make JabRef a vastly better tool and to provide you with a more enjoyable experience.

The release took this long because we changed a lot under the hood and wanted all subsystems to be stable first. 
Besides coding, we mentored contributors in their [GSoC projects](https://blog.jabref.org/tags/gsoc/), which led to many of the features below, and taught software engineering practices to newcomers in a real-world open-source project. 
Some bugs required fixes in third-party libraries, including JavaFX, which powers JabRef's UI.
We are thankful to the community providing and maintaining these libraries.

## Release Highlights

JabRef 6.0 is split into four components: the graphical user interface (GUI), the [command-line tool JabKit](#command-line-jabkit), a [language server](#language-server-vs-code-plugin) for editors such as VS Code, and an [HTTP server](#http-server-cite-as-you-write-cayw), which enables cite-as-you-write.
Most of the following highlights are about the GUI; the other three components are described [at the end](#beyond-the-gui).

### Redesigned Entry Editor, Welcome Tab, and Themes

JabRef 6.0 starts with a new Welcome tab.
The Welcome tab was a [GSoC project in 2025](https://blog.jabref.org/2025/08/14/walkthrough-and-welcome-tab/) and offers an introduction and a walkthrough to explore some of JabRef's features as well as quick access to specific preferences.

![JabRef welcome tab](../img/welcome-tab.png)

The entry editor has been redesigned, and JabRef now offers [themes](https://themes.jabref.org/).
You can now choose from a variety of themes and customize the appearance of JabRef to your liking, including dark and light modes.
In the preferences you will also find a new switch for taller or compact rows in the main table.
Our new theme system now makes it even easier to create a brand-new theme without deep JavaFX or CSS knowledge.

![Theme selection in JabRef preferences](../img/themeSelectionJabRef60Beta.png)

The new "Main" tab of the entry editor shows the fields, files, identifiers, comments, and metadata of an entry in a single scrollable list.
Optional fields can be added with one click.

![The redesigned entry editor's Main tab in JabRef](../img/mainTableTheme.png)

### Faster Search and Smoother Work with Large Libraries

This release brings several performance improvements, especially for those who have large libraries and many groups. 
These performance improvements also include faster full-text indexing, as well as switching libraries.
The search can now also match LaTeX-encoded characters and their Unicode equivalents.

### LibreOffice: CSL and BibTeX Styles, and Zotero Compatibility

The biggest new feature is the [support for CSL styles](https://blog.jabref.org/2024/08/26/GSoC-CSL/), including custom styles, and BibTeX `.bst` styles for citations and bibliographies when working with LibreOffice. 
Additionally, JabRef now allows [working with Zotero-compatible citations](https://blog.jabref.org/2026/08/15/Improved-LibreOffice-Intergration/) and importing cited entries from documents without the need to reinsert citations.

![Selecting a citation style in LibreOffice](../img/style.gif)

### AI Chat and Summaries for Linked PDFs

JabRef 6.0 includes the [AI features](https://blog.jabref.org/2024/08/21/AI-chatting/) introduced in the alpha versions: you can chat with your papers and generate summaries from linked PDFs.
You can choose an online AI provider or run models locally with Ollama or GPT4All.

![AI chat with a linked paper](../img/AiChat.png)

### OCR and Improved PDF Import

As a researcher you sometimes might encounter PDFs that are scanned or otherwise not fully searchable. 
JabRef can help you extract text from these PDFs using external OCR tools and make it available for full-text search.
The OCR feature was also developed as part of [a GSoC project](https://blog.jabref.org/2026/08/09/OCR-integration-in-JabRef/).

![Performing OCR on a PDF](../img/performing-ocr.gif)

If you import a PDF, the new metadata extraction for ISBN, DOI, and other identifiers improves the chances of turning PDFs into bibliographic entries.

### Citation Relations and Literature Discovery

The redesigned Citations tab now supports OpenAlex and OpenCitations, allowing you to explore cited and citing works of a paper. 
Before importing, you can now also review and edit discovered entries before adding them to your library.

![Reviewing an entry before adding it](../img/reviewEntry.png)

### Systematic Literature Reviews and New Fetchers

During this summer two students improved the JabRef experience for systematic literature reviews.
You can now use catalog-specific native queries in systematic literature reviews, for instance, queries in the PubMed syntax.

![Setting a catalog-specific query for a systematic literature review](../img/SLRDialog.png)

Over the years we also added new fetchers, such as OpenAlex, Europe PMC, BASE, the German National Bibliography, and BibSonomy.
You can now also provide an API key for a fetcher.

### Git Collaboration and PostgreSQL Shared Libraries

The new built-in Git workflows offer semantic diffs, commit-and-push, and automatic Git actions for collaboration.

![Git commit dialog in JabRef](../img/git-commit-dialog.png)

In terms of collaboration, we also improved the PostgreSQL shared-library synchronization and reworked how database connections are handled and stored.

![Connecting to a PostgreSQL shared database in JabRef](../img/shareddb.png)

We removed support for MySQL, MariaDB, and Oracle shared databases, because only PostgreSQL offers live synchronization between all connected users.

### New Import and Export Options, Including Typst's Hayagriva

JabRef now supports importing and exporting bibliographies in [Hayagriva](https://github.com/typst/hayagriva/blob/main/docs/file-format.md), the YAML format of Typst.
Thanks to the partnership with [CiteDrive](https://citedrive.com/), JabRef now provides import and export of your references from and to CiteDrive.
For exporting, we now have the options to support publication lists as Markdown or export all entry fields to CSV.

### Bibliography Consistency Checks and Data Quality

JabRef can now check the consistency across entries, optionally focusing on references cited in a LaTeX `.aux` file and fields used by a `.bst` style.
Improved integrity checks and more control over journal abbreviation lists help keep libraries tidy.

![Bibliography consistency check results](../img/consistencycheck_results.png)

### Beyond the GUI

#### Command Line: JabKit

JabRef now ships [`jabkit`](https://docs.jabref.org/jabkit), which offers much of JabRef's functionality on the CLI.
Examples are converting DOI to BibTeX, getting cited and citing works (useful for snowballing), extracting references from a PDF, and checking integrity of a library.

We are also working on [Agent Skills](https://github.com/JabRef/jabref/tree/main/skills) offering these features to agents.

##### JabRef in GitHub Actions

When using [GitHub for LaTeX compilation](https://doi.org/10.47397/tb/45-2/tb140peischl-pipeline), one can also use JabKit to check for consistency using [jabref-action](https://github.com/JabRef/jabref-action).

##### JabRef as Git merge driver

When collaborating, people update BibTeX files in parallel.
Sometimes, they re-sort entries.
Git merges line by line and does not know about BibTeX entries.
This can lead to merge conflicts.
[JabRef offers a Git merge driver](https://docs.jabref.org/collaborative-work/git-merge-driver), which can be used by Git to merge BibTeX files when merging branches.

#### Language Server: VS Code Plugin

JabRef is available as [VS Code plugin](https://marketplace.visualstudio.com/items?itemName=jabref.jabref-4-vscode) (Also available at [Open VSX](https://open-vsx.org/extension/JabRef/jabref-4-vscode)).
It uses JabRef as a language server: it talks either to the running GUI or to a separate server in the background.

#### HTTP Server: Cite-as-you-write (CAYW)

Many users asked for [cite-as-you-write](https://blog.jabref.org/2025/07/25/cayw-endpoint/): searching for a reference and inserting it without leaving the text editor.
JabRef's HTTP server enables this; it can be turned on in the preferences.

## Breaking Changes

We recommend upgrading from 5.15 to 6.0.
Please back up your library and your preferences first.
A subset of users might be affected by the following changes:

- **Shared Database:** shared SQL libraries now require PostgreSQL; support for MySQL, MariaDB, and Oracle has been removed.
- **Custom citation-key and file-name patterns** use simplified escaping rules.
- **Search groups** use an updated query syntax, which is equivalent to the v6 version of [searching within the library](https://docs.jabref.org/finding-sorting-and-cleaning-entries/search); JabRef offers to convert existing groups when opening older libraries.
- **Passwords** are now stored in a more secure way and use the system's keychain/keyring when available. Existing passwords are automatically migrated. At the present time, users on a Debian-based system might have to manually install a keychain or keyring.
- **Reworked CLI:** Due to the split to JabGui (for the graphical user interface) and JabKit (for the CLI), commands not requiring the GUI are moved to JabKit. Moreover, the CLIs have been redesigned to be more [human-first](https://clig.dev/#human-first-design).

## Special Thanks

We want to thank all the users who are constantly testing the latest snapshots and providing feedback!
Furthermore, we would like to thank our [donors](https://donations.jabref.org) and JabRef e.V. members who made it possible for many JabRef developers to attend JabCon and to support our work.
For regular donations, we prefer a bank transfer (tax-deductible, no fees) or GitHub Sponsors, as its fees are lower than PayPal's.

We thank all the external contributors who contributed code and reviewed Pull Requests and helped to make JabRef a better tool.

TODO: Generate the contributor

## Download

Download [6.0 from GitHub](https://github.com/JabRef/jabref/releases/tag/v6.0). 
