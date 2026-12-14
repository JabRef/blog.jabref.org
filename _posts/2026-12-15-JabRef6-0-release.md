---
title: ❄️🎄 JabRef 6.0 Release 🎄❄️
tags: [release]
date: 2026-12-15
---

Happy Holiday from the JabRef team! We have an early Christmas present for you: JabRef 6.0!
After more than two years of development, we are proud to announce the release of JabRef 6.0.
Blood, sweat, and tears went into this release to make JabRef a better tool and to provide you with a more stable and enjoyable experience.

## Release Highlights

### Redesigned Entry Editor, Welcome Tab, and Themes

- A unified Main tab brings entry fields, files, identifiers, and comments into one view.
- A new Welcome tab and customizable themes make getting started and personalizing JabRef easier.

### Faster Search and Smoother Work with Large Libraries

- Improved performance when searching, sorting, switching libraries, and working with groups.
- Faster full-text indexing and search that matches LaTeX-encoded characters and their Unicode equivalents.

### LibreOffice: CSL and BibTeX Styles, and Zotero Compatibility

- Use CSL styles, including custom styles, and BibTeX `.bst` styles for citations and bibliographies.
- Work with Zotero-compatible citations and import cited entries from documents; switch citation styles without reinserting citations.

### AI Chat and Summaries for Linked PDFs

- Chat about papers and generate summaries from linked PDFs.
- Choose an online AI provider or run models locally with Ollama or GPT4All.

### OCR and Improved PDF Import

- Extract text from scanned PDFs with external OCR tools and make it available to full-text search.
- Improved DOI, ISBN, and metadata extraction helps turn PDFs into bibliographic entries.

### Citation Relations and Literature Discovery

- Explore cited and citing works through the redesigned Citations tab, with support for OpenAlex and OpenCitations.
- Review and edit discovered entries before adding them to your library.

### Systematic Literature Reviews and New Search Sources

- Use catalog-specific native queries in systematic literature reviews.
- New search sources include OpenAlex, Europe PMC, BASE, the German National Bibliography, and BibSonomy.

### Git Collaboration and PostgreSQL Shared Libraries

- Built-in Git workflows offer semantic diffs, commit-and-push, and automatic Git actions.
- Improved PostgreSQL shared-library synchronization and saved database connections simplify collaboration.

### JabKit: Bibliography Tools for the Command Line

- Convert bibliographies, retrieve BibTeX from DOIs, and extract references from PDFs without opening the GUI.
- Run integrity and consistency checks in scripts or GitHub Actions, and merge `.bib` files with a semantic Git merge driver.

### New Import and Export Options, Including Typst's Hayagriva

- Import and export Hayagriva YAML bibliographies for Typst, and exchange libraries with CiteDrive.
- Export publication lists as Markdown or export all entry fields to CSV.

### Bibliography Consistency Checks and Data Quality

- Check consistency across entries, optionally focusing on references cited in a LaTeX `.aux` file and fields used by a `.bst` style.
- Improved integrity checks and more control over journal abbreviation lists help keep libraries tidy.

### Upgrading from 5.15: Shared Database and Configuration Changes

- Shared SQL libraries now require PostgreSQL; support for MySQL, MariaDB, and Oracle has been removed.
- Custom citation-key and file-name patterns use simplified escaping rules, and some command-line options have been renamed or removed; see the [changelog](https://github.com/JabRef/jabref/blob/main/CHANGELOG.md) when updating custom configurations and scripts.

## Special Thanks

We want to thank all the users who are constantly testing the latest snapshots and providing feedback!
Furthermore, we would like to thank our [donators](https://donations.jabref.org) and JabRef e.V. members who made it possible for many JabRef developers to attend the conference and to support our work.
In case you like to donate money regularly, we would prefer via our bank account (tax-deductible and no fees) or via GitHub Sponsors as the fees are lower than PayPal.

We thank all the external contributors who contributed code and reviewed Pull Requests and helped to make JabRef a better tool.

TODO: Generate the contributor

## Download

Download [6.0-beta2 from GitHub](https://github.com/JabRef/jabref/releases/tag/v6.0-beta.2). 
