# DNA Café

Open-source tools for reading, citing and checking the scientific literature.

I make science explainers, mostly about genetics and molecular biology. These
are the small tools I use so that what goes into a script matches what the
papers actually say.

The channel: [DNA Café on YouTube](https://www.youtube.com/@DNACafeScience).

## Tools

| Repository | What it does |
| --- | --- |
| [doi-card](https://github.com/chatgptbyreda-reda/doi-card) | Give it a DOI, get a citation card: authors, journal, year, APA and Vancouver references, and a one-line source credit. |
| [bibclean](https://github.com/chatgptbyreda-reda/bibclean) | Rebuild a clean BibTeX file from the DOIs in any text or `.bib` file: stable citation keys, LaTeX-safe escaping, nothing invented. |
| [retraction-check](https://github.com/chatgptbyreda-reda/retraction-check) | Check a DOI or a whole reference list for retractions, expressions of concern and corrections, using Crossref and OpenAlex. |
| [oa-finder](https://github.com/chatgptbyreda-reda/oa-finder) | Find the legal open-access copy of a paper through Unpaywall: version, licence and link, or an honest closed. |
| [claim-check](https://github.com/chatgptbyreda-reda/claim-check) | Put a claim beside the abstract sentences that overlap it, and flag numbers in the claim that the paper does not contain. It gives no verdict. |
| [sysreview](https://github.com/chatgptbyreda-reda/sysreview) | Carry a systematic review from question to manuscript: search strings for PubMed, Scopus and Web of Science, RIS and CSV import, deduplication, PRISMA 2020 counts, an extraction template, RoB 2 / ROBINS-I worksheets, random-effects pooling and forest plots, with every step recorded in an append-only audit log. It never makes a screening or extraction decision for you. |
| [cite-audit](https://github.com/chatgptbyreda-reda/cite-audit) | Check that a manuscript's citations and its reference list agree: missing entries, uncited references, years that disagree. |
| [journal-reqs](https://github.com/chatgptbyreda-reda/journal-reqs) | What eleven genetics journals actually require, each requirement with the page it came from, the date it was checked and the sentence that states it. |
| [pack-check](https://github.com/chatgptbyreda-reda/pack-check) | Check a submission pack against a requirements file you supply: missing documents, word and page limits, deadline, and which requirements have no source behind them. |
| [journal-reqs](https://github.com/chatgptbyreda-reda/journal-reqs) | What eleven genetics journals actually ask for (word limits, abstract limits, data availability, ORCID, charges, reporting standards), each answer carrying the page it came from, the date it was checked and the sentence itself. A limit the page does not state stays unknown. |
| [cite-audit](https://github.com/chatgptbyreda-reda/cite-audit) | Check that a manuscript's citations and its reference list agree: citations with no entry, references nobody cited, and years that disagree. It does not check that a source exists or that it says what the sentence claims. |
| [pack-check](https://github.com/chatgptbyreda-reda/pack-check) | Check a submission pack against a requirements file you supply: required documents present, word and page limits, deadline, and which requirements have no source behind them. It ships no programme of its own. |

## How these are built

Plain Python 3, standard library only, no accounts and no API keys. The tools
that need one talk to a public API: Crossref for publication metadata, Unpaywall
and OpenAlex for access and retraction status. When an API does not know something, the tool
says so rather than guessing.

Each repository has its own README with the exact command to run. Issues and
pull requests are welcome.

## Licence

MIT.
