---
title: ❄️🎄 JabRef 6.0 Release 🎄❄️
tags: [release]
date: 2026-12-17
---

Happy holiday from the JabRef team! We have an early Christmas present for you: JabRef 6.0! 

After more than two years of development, we are very proud to finally announce this release, which is a very special one to us. 
Blood, sweat and tears were shed to make JabRef a vastly better tool and to provide you with a more enjoyable experience.

You may ask: What took so long this time? The answer is simple: We changed a lot under the hood and wanted to make sure that there is stability in all JabRef subsystems before the release. 
During the development, we did not only spend time with coding but also on mentoring and supporting contributors in their GSoC projects. 
In addition, we strongly believe in the power of open-source collaboration and community involvement and are therefore happy to be able to teach software engineering practices to newcomers in a real-world open source project. 
Beyond the teaching, as usual, we added features, encountered bugs, fixed them. Some of these bugs required fixes in third party libraries. This also included fixes in the JavaFX framework that powers the UI of JabRef.
We are thankful to the community providing and maintaining these libraries.

## Release Highlights

### Redesigned Entry Editor, Welcome Tab, and Themes

The first thing you will notice if you start JabRef 6.0 is the new Welcome tab! 
The welcome tab was a GSoC project in 2025 and offers an introduction and a walkthrough to explore some of JabRef's features as well as quick access to specific preferences.

![JabRef welcome tab](../img/welcome-tab.png)

Another thing you will notice is the redesigned Entry Editor and Themes. You can now choose from a variety of themes and customize the appearance of JabRef to your liking, including dark and light modes.
In the preferences you will also find a new switch for taller or compact rows in the maintable.
Our new theme systems makes it now even easier to create a brand-new theme without deep JavaFX or CSS knowledge.

![Theme selection in JabRef preferences](../img/themeSelectionJabRef60Beta.png)

The entry editor has been redesigned to provide a more intuitive and user-friendly experience. You can now easily add, edit, and delete entries, as well as manage associated files and identifiers.

![The redesigned entry editor's Main tab in JabRef](../img/mainTableTheme.png)

### Faster Search and Smoother Work with Large Libraries

This release brings several performance improvements, especially for those who have large libraries and many groups. 
These performance improvements also include faster full text indexing, as well as switching libraries.
The search can now also match LaTeX-encoded characters and their Unicode equivalents.

### LibreOffice: CSL and BibTeX Styles, and Zotero Compatibility

The biggest new feature is the support for CSL styles, including custom styles, and BibTeX `.bst` styles for citations and bibliographies when working with LibreOffice. 
Additionally, JabRef now allows working with Zotero-compatible citations and importing cited entries from documents without the need to reinsert citations.
These changes are the result of two GsOC projects.

![Selecting a citation style in LibreOffice](../img/style.gif)

### AI Chat and Summaries for Linked PDFs

Since JabRef 6.0's alpha versions you can already use the new AI features as well: JabRef allows you to chat with your papers and generate summaries from linked PDFs.
You can choose an online AI provider or run models locally with Ollama or GPT4All.

![AI chat with a linked paper](../img/AiChat.png)

### OCR and Improved PDF Import

As a researcher you sometimes might encounter PDFs that are scanned or otherwise not fully searchable. 
JabRef can help you extract text from these PDFs using external OCR tools and make it available for full-text search.
The OCR feature was also developed as part of a GSoC project.

![Performing OCR on a PDF](../img/performing-ocr.gif)
If you import a PDF, the new metadata extraction for ISBN, DOI, and other identifiers improves the chances of turning PDFs into bibliographic entries.

### Citation Relations and Literature Discovery

Some of you might know the Mr. Dlib Search tab in the entry editor for recommending related papers. 
The redesigned Citations tab now supports OpenAlex and OpenCitations, allowing you to explore cited and citing works of a paper. 
Before importing, you can now also review and edit discovered entries before adding them to your library.

![Reviewing an entry before adding it](../img/reviewEntry.png)

### Systematic Literature Reviews and New Fetcher

During this summer two students improved the JabRef experience for systematic literature reviews.
You can now use catalog-specific native queries in systematic literature reviews, for example some Medline/Pubmed only supported query format.

![Setting a catalog-specific query for a systematic literature review](../img/SLRDialog.png)
Over the years we also added new fetchers, such as OpenAlex, Europe PMC, BASE, the German National Bibliography, and BibSonomy.
Despite these OpenAccess features, we added support for providing an API key for a fetcher.

### Git Collaboration and PostgreSQL Shared Libraries

The new built-in Git workflows offer semantic diffs, commit-and-push, and automatic Git actions for collaboration.

![Git commit dialog in JabRef](../img/git-commit-dialog.png) 
In terms of collaboration, we also improved the PostgreSQL shared-library synchronization and added a revamped handling and storing of database connections.

![Connecting to a PostgreSQL shared database in JabRef](../img/shareddb.png)

Due to technical limitations, we removed support for Oracle and MySQL shared databases.

### JabKit: Bibliography Tools for the Command Line

You do not want to use JabRef's UI and are more a console person? Or want to use JabRef in your AI workflows? JabKit has you covered!
Easily convert bibliographies, retrieve BibTeX from DOIs, and extract references from PDFs without opening the GUI.
You can now also use features like integrity and consistency checks in scripts or GitHub Actions, and merge `.bib` files with a semantic Git merge driver.

### New Import and Export Options, Including Typst's Hayagriva

Typst is the new kid on the block, and JabRef  supports importing and exporting bibliographies in Typst's Hayagriva YAML format
Thanks to the partnership with CiteDrive, JabRef now provides import and export of your references from and to CiteDrive.
For exporting, we now have the options to support publication lists as Markdown or export all entry fields to CSV.

### Bibliography Consistency Checks and Data Quality

- Check consistency across entries, optionally focusing on references cited in a LaTeX `.aux` file and fields used by a `.bst` style.
- Improved integrity checks and more control over journal abbreviation lists help keep libraries tidy.

![Bibliography consistency check results](../img/consistencycheck_results.png)

## Breaking Changes

To upgrade from 5.15 to 6.0 is possible and recommended. To rule out any unexpected surprises, please create a backup of your library file and your preferences, before you do so. A subset of users might be affected by the following changes:

- **Shared Database:** shared SQL libraries now require PostgreSQL; support for MySQL, MariaDB, and Oracle has been removed.
- **Custom citation-key and file-name patterns** use simplified escaping rules, and some command-line options have been renamed or removed; see the [changelog](https://github.com/JabRef/jabref/blob/main/CHANGELOG.md) when updating custom configurations and scripts.
- **Search groups** use an updated query syntax, which is equivalent to the v6 version of [searching within the library](https://docs.jabref.org/finding-sorting-and-cleaning-entries/search); JabRef offers to convert existing groups when opening older libraries.
- **Passwords** are now stored in a more secure way and use the System's keychain/keyring when available. Existing passwords are automatically migrated. At the present time, users on a Debian based system might have to manually install a keychain or keyring.

## Special Thanks

We want to thank all the users who are constantly testing the latest snapshots and providing feedback!
Furthermore, we would like to thank our [donators](https://donations.jabref.org) and JabRef e.V. members who made it possible for many JabRef developers to attend the conference and to support our work.
In case you like to donate money regularly, we would prefer via our bank account (tax-deductible and no fees) or via GitHub Sponsors as the fees are lower than PayPal.

We thank all the external contributors who contributed code and reviewed Pull Requests and helped to make JabRef a better tool.

TODO: Generate the contributor

## Download

Download [6.0 from GitHub](https://github.com/JabRef/jabref/releases/tag/v6.0). 
