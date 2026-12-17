---
title: "JabRef 6.0: Ready to unwrap 🎁"
tags: [release]
date: 2026-12-17
---

JabRef 6.0 is here! 🎉

Happy holidays from the JabRef team!
After more than two years of development, we have an early Christmas present for you, and we are very proud of it.

If you only have time to unwrap three things, start with these:

- 🔍 [Scanned PDFs become searchable](#search-and-question-your-pdfs-even-the-scanned-ones), and you can chat with your papers.
- 🤝 [You and your Zotero-using co-authors](#write-in-libreoffice-with-co-authors-who-use-zotero) can cite in the same LibreOffice document.
- 🔀 [Git support that understands BibTeX](#share-a-library-without-fighting-merge-conflicts) helps you to work on a library together.

There's more: [a fresh look](#feel-at-home-from-the-first-start), [new ways to discover papers](#find-the-papers-you-did-not-know-about), [a check for inconsistent entries](#spot-inconsistent-entries-before-your-reviewers-do) and [JabRef in your text editor, terminal and CI](#use-jabref-without-leaving-your-editor).

This release took a while because we changed a lot under the hood and wanted everything to be stable first.
Some bugs even had to be fixed in third-party libraries such as JavaFX, which powers JabRef's UI.
Thank you to everyone who maintains them!

We also spent that time mentoring newcomers to open source.
Many of the features below started as [Google Summer of Code (GSoC) projects](https://blog.jabref.org/tags/gsoc/), and you will meet the people behind them along the way. ❤️

Coming from JabRef 5?
Please read [what to know before upgrading](#before-you-upgrade) first.
Then [download JabRef 6.0](#download) and enjoy the release!

*The JabRef team*

## Feel at home from the first start

A new reference manager can be a lot to take in.
JabRef now greets you with a Welcome tab: open a library, change the most common settings with a few clicks or let a walkthrough show you step by step how to link PDFs or create groups.

![The Welcome tab with recent libraries, quick settings and walkthroughs](../img/welcome-tab.png)

Once your library is open, you no longer have to hunt for a field across several tabs.
The new "Main" tab of the entry editor shows the fields, files, identifiers, comments and metadata of an entry in a single scrollable list.
Is an optional field missing?
Add it with one click.

![The Main tab of the entry editor, with buttons for adding further fields below the existing ones](../img/mainTableTheme.png)

Adding papers is simpler, too.
There is now one dialog for [new entries](https://docs.jabref.org/collect), whether you have an identifier, a URL, a [plain-text citation](https://docs.jabref.org/collect/newentryfromplaintext) or BibTeX source.
Copy a DOI, an ISBN or an arXiv ID before you open it, and JabRef has already filled it in.

And if you spend your days in JabRef, it should look the way you like.
Pick one of the [community themes](https://themes.jabref.org/), such as Nord or Everforest, directly in the preferences, and choose separately whether JabRef is light, dark or follows your system.
For your own theme, you only write the CSS that differs from the selected theme.
You can also switch between taller and compact rows in the main table.

![The theme selection in the preferences, with a dark and a light preview](../img/themeSelectionJabRef60Beta.png)

Thanks, [Yubo Cao](https://github.com/yubo-cao), for [the Welcome tab and the walkthroughs](https://blog.jabref.org/2025/08/14/walkthrough-and-welcome-tab/)!

## Search and question your PDFs, even the scanned ones

You know the sentence is in that old article, but the search finds nothing, because the PDF is just a stack of scanned images.
JabRef can now extract the text with [external OCR tools](https://docs.jabref.org/advanced/ocr) such as Tesseract or Docling.
After that, the full-text search finds it.

![Running OCR on a linked PDF](../img/performing-ocr.gif)

Sometimes you don't know the words to search for.
In that case, ask: in the AI chat, you can put questions to a paper, for example which metrics the authors used for their evaluation.
JabRef can also generate a summary of a linked PDF.
You choose whether to use an online AI provider or to run the models locally, for example with Ollama.

![The AI chat answering which metrics the authors of a paper used](../img/AiChat.png)

Two more things help when you work with PDFs:

- **Jump from an annotation to the page.** You highlighted something months ago and now need the context. Double-click the annotation in JabRef, and your PDF reader opens at that spot.
- **Turn PDFs into entries.** JabRef is now better at recognizing the ISBN, DOI and other identifiers in a PDF, which increases the chances of getting a proper entry when you import it.

Thanks, [Zeyad Abdelfattah](https://github.com/ZiadAbdElFatah), for [the OCR integration](https://blog.jabref.org/2026/08/09/OCR-integration-in-JabRef/) and [Ruslan](https://github.com/InAnYan) for [the AI features](https://blog.jabref.org/2024/08/21/AI-chatting/)!

## Write in LibreOffice with co-authors who use Zotero

You use JabRef, your co-author uses Zotero and the paper is a LibreOffice document.
Until now, one of you had to switch.
With the new Zotero compatibility mode, both tools can read each other's citations, and you can import the cited entries from such a document into your library.

The next journal wants a different citation style?
Select it, and JabRef updates your citations without you having to insert them again.
You can now choose from CSL styles, including your own, and BibTeX `.bst` styles.

![Selecting a citation style for a LibreOffice document](../img/style.gif)

Thanks, [Subhramit Basu](https://github.com/subhramit), for [the CSL support](https://blog.jabref.org/2024/08/26/GSoC-CSL/) and [Hancong Zhang](https://github.com/pluto-han) for [the Zotero compatibility](https://blog.jabref.org/2026/08/15/Improved-LibreOffice-Intergration/)!

## Find the papers you did not know about

One good paper usually leads to the next.
The redesigned "Citations" tab shows which works a paper cites and which works cite it, now also with data from OpenAlex and OpenCitations.
When something interesting turns up, you can review and edit the entry before it goes into your library.

![Reviewing the first of five entries before adding them to the library](../img/reviewEntry.png)

If you are working on a systematic literature review, you need more control.
A general query is always a compromise between catalogs, so you can now give each catalog its own [native query](https://blog.jabref.org/2026/08/01/systematic-literature-reviews-in-jabref/).
For instance, PubMed gets a query in PubMed syntax, while the other catalogs still use your general one.

![Setting a native PubMed query for a systematic literature review](../img/slrNativeQuery-500px.png)

There are also more places to search: new fetchers include OpenAlex, Europe PMC, BASE, the German National Bibliography and BibSonomy.
For fetchers that support it, you can provide your own API key.

Thanks, [Faneesh Juneja](https://github.com/faneeshh) and [Loay Tarek](https://github.com/LoayTarek5), for the improved literature reviews!

## Share a library without fighting merge conflicts

Two people add papers to the same `.bib` file, one of them also re-sorts it and Git reports a conflict.
Git compares lines and knows nothing about BibTeX entries.
JabRef does: its new [Git integration](https://docs.jabref.org/collaborative-work/git-integration) merges entry by entry, and if two changes really contradict each other, you decide field by field.

You don't need the command line for this.
You can see what changed in your library, commit and push in one go or let JabRef commit, pull and push automatically.

![The Git menu and the commit dialog](../img/git-commit-dialog.png)

Do you write in Overleaf?
Push your library to GitHub and [let Overleaf fetch it from there](https://blog.jabref.org/2025/12/04/overleaf-support/).
And if you merge branches outside of JabRef, our [Git merge driver](https://docs.jabref.org/collaborative-work/git-merge-driver) brings the same understanding of BibTeX to Git itself.

If your group prefers a database, you can share a library via PostgreSQL.
We improved the synchronization and reworked how connections are handled and stored.

![Connecting to a shared PostgreSQL database](../img/shareddb.png)

Thanks, [Wanling](https://github.com/wanling0000), for [bringing Git to JabRef](https://blog.jabref.org/2025/11/11/introducing-git-integration-in-jabref/)!

## Spot inconsistent entries before your reviewers do

The deadline is close, and half of your articles have page numbers while the other half don't.
The new [consistency check](https://docs.jabref.org/finding-sorting-and-cleaning-entries/checkconsistency) compares entries of the same type and lists those whose fields differ from the rest.

![The results of the consistency check, listed by entry type](../img/consistencycheck_results.png)

You don't have to clean up your whole library for one paper.
Give JabRef the `.aux` file of your LaTeX document to check only the references you cite, and a `.bst` style to check only the fields that this style uses.
Improved integrity checks and more control over the journal abbreviation lists help with the rest.

Thanks, [Priyanshu Gupta](https://github.com/priyanshu16095), for [the consistency check window](https://blog.jabref.org/2025/03/08/Consistency-Check/)!

## Use JabRef without leaving your editor

You are in the middle of a sentence and need a citation.
With [cite-as-you-write](https://blog.jabref.org/2025/07/25/cayw-endpoint/), you search your library and insert the reference without leaving your text editor.
To use it, turn on JabRef's HTTP server in the preferences.

![Searching for entries about health from within TeXstudio](../img/cayw-search.png)

JabRef now also works in other places:

- **In VS Code:** the JabRef plugin, available in the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=jabref.jabref-4-vscode) and at [Open VSX](https://open-vsx.org/extension/JabRef/jabref-4-vscode), connects VS Code to JabRef's language server, either in the running GUI or as a separate server in the background.
- **On the command line:** [JabKit](https://docs.jabref.org/jabkit) converts DOIs to BibTeX, gets cited and citing works, extracts references from a PDF and checks the integrity of a library.
- **In GitHub Actions:** if you [compile your LaTeX documents on GitHub](https://doi.org/10.47397/tb/45-2/tb140peischl-pipeline), [jabref-action](https://github.com/JabRef/jabref-action) checks the consistency of your library as well.
- **In AI agents:** we are working on [Agent Skills](https://github.com/JabRef/jabref/tree/main/skills) that offer JabKit's features to agents.

Thanks, [Philip](https://github.com/palukku), for cite-as-you-write!

## Also new

Large libraries with many groups feel faster, especially when you switch between them or index full texts.
With the experimental PostgreSQL-based search, a search also matches LaTeX-encoded characters and their Unicode equivalents.
Typst users can import and export [Hayagriva](https://github.com/typst/hayagriva/blob/main/docs/file-format.md) files.
Thanks to our partnership with [CiteDrive](https://citedrive.com/), you can exchange references with it in both directions, and publication lists can be exported as Markdown and the standard BibTeX fields to CSV.
Almost everything now works with the keyboard, and you can [customize the shortcuts](https://docs.jabref.org/setup/customkeybindings).
Books can [show their cover](https://blog.jabref.org/2026/02/22/JabRef6-0-alpha5/), and conference papers their [ICORE ranking](https://portal.core.edu.au/).
Groups can be created automatically [by date](https://docs.jabref.org/finding-sorting-and-cleaning-entries/groups#using-the-publication-date) or entry type, and linked files can be [renamed automatically](https://docs.jabref.org/finding-sorting-and-cleaning-entries/filelinks#filename-format-and-file-directory-pattern) when an entry changes.
Last but not least, JabRef is now available for Linux on ARM64. 🐧

Of course, there is a lot more in this release.
The [changelog](https://github.com/JabRef/jabref/blob/v6.0/CHANGELOG.md) has all the details.

## Before you upgrade

We recommend upgrading from 5.15 to 6.0. **Please back up your library and your preferences first**, because some of the following changes might affect you:

- **You share a library via MySQL, MariaDB or Oracle.** Shared databases now require PostgreSQL because only PostgreSQL offers live synchronization between all connected users.
- **You use custom patterns for [citation keys](https://docs.jabref.org/setup/citationkeypatterns) or file names.** The escaping rules are simpler now, so please check your patterns.
- **You use search groups.** They now use the same query syntax as the [search within the library](https://docs.jabref.org/finding-sorting-and-cleaning-entries/search). When you open an older library, JabRef offers to convert your groups.
- **You saved passwords in JabRef.** They are now stored in a more secure way and use your system's keychain or keyring when available. JabRef migrates existing passwords automatically. On Debian-based systems, you might have to install a keyring manually.
- **You wrote your own theme.** The `-jr-*` color variables have been replaced by `-color-*` variables, so CSS files written for JabRef 5 need to be adapted. You can find updated versions of the community themes at [themes.jabref.org](https://themes.jabref.org/).
- **You call JabRef from scripts.** Commands that don't need the GUI have moved to JabKit, and we redesigned the command-line interfaces to be more [human-first](https://clig.dev/#human-first-design).

## Thank you!

Thank you to everyone who tested the latest snapshots and gave feedback. ❤️
You made this release better.

Thank you to our [donors](https://donations.jabref.org) and the members of JabRef e.V.
You support our work and made it possible for many JabRef developers to attend JabCon.
If you would like to donate regularly, we prefer a bank transfer (tax-deductible, no fees) or GitHub Sponsors, as its fees are lower than PayPal's.

And thank you to everyone who contributed code and reviewed pull requests!
The following people helped between 6.0-beta.2 and 6.0; the posts on the [earlier 6.0 releases](https://blog.jabref.org/tags/release/) list everyone else.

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

[Get JabRef 6.0 from GitHub](https://github.com/JabRef/jabref/releases/tag/v6.0), and tell us in the [forum](https://discourse.jabref.org/) what you think.

Happy citing! 🎄
