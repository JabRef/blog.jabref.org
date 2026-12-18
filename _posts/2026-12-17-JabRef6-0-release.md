---
title: "🎁 JabRef 6.0: Ready to unwrap 🎁"
tags: [release]
date: 2026-12-17
---

Happy holidays from the JabRef team! We have an early Christmas present for you: JabRef 6.0! 

After more than two years of development, we are very proud to finally announce this release, which is a very special one to us. 
Blood, sweat and tears were shed to make JabRef a vastly better tool and to provide you with a more enjoyable experience.

The release took this long because we changed a lot under the hood and wanted all subsystems to be stable first. 
Besides coding, we mentored contributors in their [GSoC projects](https://blog.jabref.org/tags/gsoc/) (which led to many of the features below) and taught software engineering practices to newcomers in a real-world open-source project. 
In addition, some bugs required fixes in third-party libraries, including JavaFX, which powers JabRef's UI.
We are therefore thankful to the community providing and maintaining these libraries.

## Release Highlights

JabRef 6.0 is split into four components: the graphical user interface (GUI), the [command-line tool JabKit](#command-line-jabkit), a [language server](#language-server-vs-code-plugin) for editors such as VS Code and an [HTTP server](#http-server-cite-as-you-write-cayw), which enables cite-as-you-write.
Most of the following highlights are about the GUI; the other three components are described [at the end](#beyond-the-gui).

### Redesigned Entry Editor, Welcome Tab and Themes

The first thing you will notice when you start JabRef 6.0 is the new Welcome tab.
It was a [GSoC project in 2025](https://blog.jabref.org/2025/08/14/walkthrough-and-welcome-tab/) and offers an introduction and a walkthrough to explore some of JabRef's features as well as quick access to specific preferences.

![JabRef welcome tab](../img/Welcome-tab-v6.0-light.png)

Another thing you will notice is the reworked theming.
While JabRef 5 already offered a light and a dark theme as well as custom CSS files, JabRef 6.0 additionally ships [community themes](https://themes.jabref.org/) such as Nord and Everforest, which you can select directly in the preferences.
Moreover, you can now choose the color scheme (light, dark or following the system) independently of the theme.
Creating your own theme has become easier, too: a custom CSS file is now applied on top of the selected theme and therefore only needs to contain what you want to change.
Besides the themes, the preferences also offer a new switch for taller or compact rows in the main table.

![Theme selection in JabRef preferences](../img/themeSelectionJabRef60Beta.png)

We also redesigned the entry editor: its new "Main" tab shows the fields, files, identifiers, comments and metadata of an entry in a single scrollable list.
If you need further optional fields, you can add them with one click.

![The redesigned entry editor's Main tab in JabRef](../img/mainTableTheme.png)

### One Dialog for New Entries

JabRef now has a single dialog for [creating entries](https://docs.jabref.org/collect): you can enter an identifier, a URL, a [plain-text citation](https://docs.jabref.org/collect/newentryfromplaintext) or BibTeX source.
If your clipboard contains a DOI, an ISBN or an arXiv ID, JabRef recognizes it and fills it in.

### Faster Search and Smoother Work with Large Libraries

This release brings several performance improvements, especially for those who have large libraries and many groups. 
For instance, full-text indexing and switching between libraries are now faster.
If you enable the experimental PostgreSQL-based search in the preferences, the search also matches LaTeX-encoded characters and their Unicode equivalents.

### LibreOffice: CSL and BibTeX Styles and Zotero Compatibility

The biggest new feature for working with LibreOffice is the [support for CSL styles](https://blog.jabref.org/2024/08/26/GSoC-CSL/) (including custom styles) and BibTeX `.bst` styles for citations and bibliographies. 
Additionally, JabRef now allows [working with Zotero-compatible citations](https://blog.jabref.org/2026/08/15/Improved-LibreOffice-Intergration/) and importing the cited entries from such documents.
Furthermore, you can now switch the citation style without reinserting your citations.

![Selecting a citation style in LibreOffice](../img/style.gif)

### AI Chat and Summaries for Linked PDFs

JabRef 6.0 includes the [AI features](https://blog.jabref.org/2024/08/21/AI-chatting/) introduced in the alpha versions: you can chat with your papers, generate summaries from linked PDFs or [interpret plain-text citations via LLM](https://docs.jabref.org/collect/newentryfromplaintext#llm). For this, you can either choose an online AI provider or run the models locally, for example with Ollama.

![AI chat with multiple linked papers](../img/AI-Chat-with-Groups-v6.0-light.png)

### OCR and Improved PDF Import

As a researcher, you might sometimes encounter PDFs that are scanned or otherwise not fully searchable. 
In this case, JabRef can now help you extract the text using [external OCR tools](https://docs.jabref.org/advanced/ocr) such as Tesseract or Docling and make it available for full-text search.
Like the Welcome tab, the OCR feature was developed as part of [a GSoC project](https://blog.jabref.org/2026/08/09/OCR-integration-in-JabRef/).

![Performing OCR on a PDF](../img/performing-ocr.gif)

We also improved the PDF import itself: the new metadata extraction for ISBN, DOI and other identifiers increases the chances of turning PDFs into bibliographic entries.

### Citation Relations and Literature Discovery

The redesigned Citations tab now supports OpenAlex and OpenCitations, allowing you to explore cited and citing works of a paper. 
If you discover an interesting paper this way, you can now review and edit its entry before adding it to your library.

![Reviewing an entry before adding it](../img/reviewEntry.png)

### Systematic Literature Reviews and New Fetchers

This summer, two students improved the JabRef experience for systematic literature reviews.
As a result, you can now use [catalog-specific native queries](https://blog.jabref.org/2026/08/01/systematic-literature-reviews-in-jabref/), for instance, queries in the PubMed syntax.

![Setting a native PubMed query for a systematic literature review](../img/slrNativeQuery-500px.png)

Over the years, we also added new fetchers, such as OpenAlex, Europe PMC, BASE, the German National Bibliography and BibSonomy.
For fetchers that support it, you can now also provide your own API key.

### Git Collaboration and PostgreSQL Shared Libraries

The new [built-in Git workflows](https://docs.jabref.org/collaborative-work/git-integration) offer semantic diffs, commit-and-push and automatic Git actions for collaboration.
If you write in Overleaf, you can push your library to GitHub and [let Overleaf fetch it from there](https://blog.jabref.org/2025/12/04/overleaf-support/).

![Git commit dialog in JabRef](../img/git-commit-dialog.png)

Alternatively, you can collaborate using a shared PostgreSQL database.
For this, we improved the synchronization and reworked how database connections are handled and stored.

![Connecting to a PostgreSQL shared database in JabRef](../img/shareddb.png)

However, we removed support for MySQL, MariaDB and Oracle shared databases because only PostgreSQL offers live synchronization between all connected users.

### New Import and Export Options, Including Typst's Hayagriva

JabRef now supports importing and exporting bibliographies in [Hayagriva](https://github.com/typst/hayagriva/blob/main/docs/file-format.md), the YAML format of Typst.
Thanks to the partnership with [CiteDrive](https://citedrive.com/), you can also import your references from CiteDrive and export them to it.
Furthermore, you can now export publication lists as Markdown and the standard BibTeX fields to CSV.

### Bibliography Consistency Checks and Data Quality

JabRef can now [check the consistency across entries](https://docs.jabref.org/finding-sorting-and-cleaning-entries/checkconsistency), optionally focusing on references cited in a LaTeX `.aux` file and fields used by a `.bst` style.
In addition, improved integrity checks and more control over journal abbreviation lists help keep libraries tidy.

![Bibliography consistency check results](../img/consistencycheck_results.png)

### More Improvements

Almost everything in JabRef can now be used with the keyboard, and you can [customize the shortcuts](https://docs.jabref.org/setup/customkeybindings).
For books, JabRef can [show the cover](https://blog.jabref.org/2026/02/22/JabRef6-0-alpha5/), and for conference papers, it can look up the [ICORE ranking](https://portal.core.edu.au/).
Moreover, groups can be created automatically [by date](https://docs.jabref.org/finding-sorting-and-cleaning-entries/groups#using-the-publication-date) or entry type, and linked files can be [renamed automatically](https://docs.jabref.org/finding-sorting-and-cleaning-entries/filelinks#filename-format-and-file-directory-pattern) when an entry changes.
JabRef is now also available for Linux on ARM64.

### Beyond the GUI

#### Command Line: JabKit

JabRef now ships [`jabkit`](https://docs.jabref.org/jabkit), which offers much of JabRef's functionality on the CLI.
For example, it supports converting DOIs to BibTeX, getting cited and citing works (useful for snowballing), extracting references from a PDF and checking the integrity of a library.

We are also working on [Agent Skills](https://github.com/JabRef/jabref/tree/main/skills) offering these features to agents.

##### JabRef in GitHub Actions

If you use [GitHub for LaTeX compilation](https://doi.org/10.47397/tb/45-2/tb140peischl-pipeline), you can also let JabKit check the consistency of your library with [jabref-action](https://github.com/JabRef/jabref-action).

##### JabRef as Git merge driver

When collaborating, people update BibTeX files in parallel and sometimes even re-sort the entries.
Since Git merges line by line and does not know about BibTeX entries, this can lead to merge conflicts.
Therefore, [JabRef offers a Git merge driver](https://docs.jabref.org/collaborative-work/git-merge-driver), which Git can use to merge BibTeX files when merging branches.

#### Language Server: VS Code Plugin

JabRef is available as a [VS Code plugin](https://marketplace.visualstudio.com/items?itemName=jabref.jabref-4-vscode) (also available at [Open VSX](https://open-vsx.org/extension/JabRef/jabref-4-vscode)).
It uses JabRef as a language server: it talks either to the running GUI or to a separate server in the background.

#### HTTP Server: Cite-as-you-write (CAYW)

Many users asked for [cite-as-you-write](https://blog.jabref.org/2025/07/25/cayw-endpoint/): searching for a reference and inserting it without leaving the text editor.
JabRef's HTTP server now makes this possible; you can turn it on in the preferences.

## Breaking Changes

We recommend upgrading from 5.15 to 6.0.
However, please back up your library and your preferences first because some users might be affected by the following changes:

- **Shared Database:** shared SQL libraries now require PostgreSQL; support for MySQL, MariaDB and Oracle has been removed.
- **Custom [citation-key](https://docs.jabref.org/setup/citationkeypatterns) and file-name patterns** use simplified escaping rules.
- **Search groups** use an updated query syntax, which is equivalent to the v6 version of [searching within the library](https://docs.jabref.org/finding-sorting-and-cleaning-entries/search); JabRef offers to convert existing groups when opening older libraries.
- **Passwords** are now stored in a more secure way and use the system's keychain/keyring when available. Existing passwords are automatically migrated. Without a working keyring, JabRef cannot retrieve or save passwords and offers no alternative storage. On Debian-based systems, you may need to install [GNOME Keyring](https://packages.debian.org/stable/gnome-keyring) (`sudo apt install gnome-keyring`) and log out and back in.
- **Custom themes:** the `-jr-*` color variables have been replaced by `-color-*` variables; custom CSS files written for JabRef 5 therefore need to be adapted. [themes.jabref.org](https://themes.jabref.org/) offers updated versions of the community themes.
- **Reworked CLI:** Due to the split to JabGui (for the graphical user interface) and JabKit (for the CLI), commands not requiring the GUI are moved to JabKit. Moreover, the CLIs have been redesigned to be more [human-first](https://clig.dev/#human-first-design).

## Special Thanks

We want to thank all the users who are constantly testing the latest snapshots and providing feedback!
Furthermore, we would like to thank our [donors](https://donations.jabref.org) and JabRef e.V. members who made it possible for many JabRef developers to attend JabCon and to support our work.
For regular donations, we prefer a bank transfer (tax-deductible, no fees) or GitHub Sponsors, as its fees are lower than PayPal's.

We thank all the external contributors who contributed code and reviewed Pull Requests and helped to make JabRef a better tool.

The following contributors helped between 6.0-beta.2 and 6.0; the posts on the [earlier 6.0 releases](https://blog.jabref.org/tags/release/) list everyone else.

|  |  |  |  |
| --  | --  | --  | --  |
| [<img alt="Adarsh Baraily" src="https://avatars.githubusercontent.com/u/304596186?v=4&w=117" width="117">](https://github.com/adarsh-baraily) | [<img alt="Alexandre Moura" src="https://avatars.githubusercontent.com/u/134338367?v=4&w=117" width="117">](https://github.com/a26moura) | [<img alt="Aman Gautam" src="https://avatars.githubusercontent.com/u/148102821?v=4&w=117" width="117">](https://github.com/Gautam-aman) | [<img alt="Anish Kumar Singh" src="https://avatars.githubusercontent.com/u/214208353?v=4&w=117" width="117">](https://github.com/AnishKmSingh) |
| [Adarsh Baraily](https://github.com/adarsh-baraily) | [Alexandre Moura](https://github.com/a26moura) | [Aman Gautam](https://github.com/Gautam-aman) | [Anish Kumar Singh](https://github.com/AnishKmSingh) |
| [<img alt="Brian Yoo" src="https://avatars.githubusercontent.com/u/9029821?v=4&w=117" width="117">](https://github.com/bgyoo970) | [<img alt="Caroline Marques Lau" src="https://avatars.githubusercontent.com/u/128255216?v=4&w=117" width="117">](https://github.com/cmarqueslau) | [<img alt="Dannys2603" src="https://avatars.githubusercontent.com/u/81494294?v=4&w=117" width="117">](https://github.com/dannys2603) | [<img alt="Dark Blue" src="https://avatars.githubusercontent.com/u/100749180?v=4&w=117" width="117">](https://github.com/pluto-han) |
| [Brian Yoo](https://github.com/bgyoo970) | [Caroline Marques Lau](https://github.com/cmarqueslau) | [Dannys2603](https://github.com/dannys2603) | [Dark Blue](https://github.com/pluto-han) |
| [<img alt="jjaime21" src="https://avatars.githubusercontent.com/u/179722300?v=4&w=117" width="117">](https://github.com/jjaime21) | [<img alt="Kshitij Landge" src="https://avatars.githubusercontent.com/u/203108352?v=4&w=117" width="117">](https://github.com/Kshitij1349) | [<img alt="Lalit Kishore R" src="https://avatars.githubusercontent.com/u/192498766?v=4&w=117" width="117">](https://github.com/doraem-on) | [<img alt="Mahesh Bhosale" src="https://avatars.githubusercontent.com/u/233565011?v=4&w=117" width="117">](https://github.com/bhosale-mahesh) |
| [jjaime21](https://github.com/jjaime21) | [Kshitij Landge](https://github.com/Kshitij1349) | [Lalit Kishore R](https://github.com/doraem-on) | [Mahesh Bhosale](https://github.com/bhosale-mahesh) |
| [<img alt="Marcos Vinícius" src="https://avatars.githubusercontent.com/u/128616869?v=4&w=117" width="117">](https://github.com/vssmarcos) | [<img alt="Mayank" src="https://avatars.githubusercontent.com/u/201369671?v=4&w=117" width="117">](https://github.com/mac146) | [<img alt="MelinaBelh" src="https://avatars.githubusercontent.com/u/164410474?v=4&w=117" width="117">](https://github.com/MelinaBelh) | [<img alt="Nitya Nara" src="https://avatars.githubusercontent.com/u/200119176?v=4&w=117" width="117">](https://github.com/nityanara) |
| [Marcos Vinícius](https://github.com/vssmarcos) | [Mayank](https://github.com/mac146) | [MelinaBelh](https://github.com/MelinaBelh) | [Nitya Nara](https://github.com/nityanara) |
| [<img alt="PedroSarmento2007" src="https://avatars.githubusercontent.com/u/185437282?v=4&w=117" width="117">](https://github.com/PedroSarmento2007) | [<img alt="Prince Gour" src="https://avatars.githubusercontent.com/u/114278299?v=4&w=117" width="117">](https://github.com/gourprince222) | [<img alt="Sachin SureshChandra Yadav" src="https://avatars.githubusercontent.com/u/223622473?v=4&w=117" width="117">](https://github.com/SachinyadavAug20) | [<img alt="shubham-dev-stack" src="https://avatars.githubusercontent.com/u/225232251?v=4&w=117" width="117">](https://github.com/Shubham-dev-stack) |
| [PedroSarmento2007](https://github.com/PedroSarmento2007) | [Prince Gour](https://github.com/gourprince222) | [Sachin SureshChandra Yadav](https://github.com/SachinyadavAug20) | [shubham-dev-stack](https://github.com/Shubham-dev-stack) |
| [<img alt="Stefan Richthofer" src="https://avatars.githubusercontent.com/u/4356260?v=4&w=117" width="117">](https://github.com/Stewori) | [<img alt="Taha" src="https://avatars.githubusercontent.com/u/150716651?v=4&w=117" width="117">](https://github.com/Tahaa00) | [<img alt="theo canuto" src="https://avatars.githubusercontent.com/u/136536318?v=4&w=117" width="117">](https://github.com/canutoth) | [<img alt="Utkarsh Singh Chauhan" src="https://avatars.githubusercontent.com/u/279616405?v=4&w=117" width="117">](https://github.com/USC-dot) |
| [Stefan Richthofer](https://github.com/Stewori) | [Taha](https://github.com/Tahaa00) | [theo canuto](https://github.com/canutoth) | [Utkarsh Singh Chauhan](https://github.com/USC-dot) |
| [<img alt="Vadim Lazuk" src="https://avatars.githubusercontent.com/u/8135225?v=4&w=117" width="117">](https://github.com/Inf1mum) | [<img alt="Wanling" src="https://avatars.githubusercontent.com/u/164749591?v=4&w=117" width="117">](https://github.com/wanling0000) | [<img alt="Yash" src="https://avatars.githubusercontent.com/u/205486857?v=4&w=117" width="117">](https://github.com/yashh7p) |  |
| [Vadim Lazuk](https://github.com/Inf1mum) | [Wanling](https://github.com/wanling0000) | [Yash](https://github.com/yashh7p) |  |

## Download

Download [6.0 from GitHub](https://github.com/JabRef/jabref/releases/tag/v6.0). 

Happy citing! 🎄
