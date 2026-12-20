# Aimosti DNA reference: MCP server and API

A hosted, read-only MCP server and JSON API with short, sourced reference summaries: what consumer
DNA files can read, pharmacogenes, medications with gene-based guidance, inherited conditions and
guides. Free, no account, no key, no sign-in.

- MCP server: `https://www.aimosti.com/mcp` (Streamable HTTP)
- API: `https://www.aimosti.com/api/v1` (OpenAPI document at `/api/v1/openapi.json`)
- Documentation: https://www.aimosti.com/developers

It returns no personal results. It takes no uploads and no genetic data. Every record carries its
sources and a link to the full page on aimosti.com. Gene and medication records also say which
kinds of DNA file Aimosti's reports read the gene from, and records link Aimosti's free file
check. Links to aimosti.com carry a campaign tag (`utm_source=mcp` or `api`) so that visits from
an assistant can be counted.

This repository holds the connection instructions and the registry entry (`server.json`). The
server is hosted by Aimosti Oy; its source code is not published here.

## Connect

Enter the address exactly as written, with the `www.` prefix. Without the prefix it only
redirects, and some clients stop at a redirect. The server needs no sign-in, so choose the option
for no authentication where a client asks.

**Claude.** The server is listed in the Claude directory as Aimosti DNA reference:
https://claude.ai/directory/aimosti-reference. Sign in there and add it. To add it by hand
instead: on claude.ai, open Customize, then Connectors. Click Add, then Add custom connector.
Enter `https://www.aimosti.com/mcp`, click Continue and set the sign-in method to No sign-in. Click
Add. In a chat, turn the connector on from the plus button.

**Claude Code.**

```
claude mcp add --transport http aimosti https://www.aimosti.com/mcp
```

**ChatGPT.** Follow OpenAI's help page "Connecting custom MCP servers in ChatGPT"
(https://help.openai.com/en/articles/12584461): open Plugins, select the plus button, then Add
custom MCP server, and enter the address above under Connection.

**VS Code.** Open the Command Palette and run `MCP: Add Server`. Choose the HTTP type, enter the
address and give the server an ID.

**Other clients.** Any client that supports remote MCP servers over Streamable HTTP connects with
the address above and no sign-in.

## Tools

Twelve tools, all read only. None accepts a genotype or anything that identifies a person;
`identify_dna_file` reads only a file's header lines and drops any data row.

| Tool | What it returns |
|---|---|
| `what_a_dna_file_reads` | How much of the Aimosti reference panel one consumer DNA file type was measured to read, by group, with the measurement date. Without `file_type`, the measured file types with their keys, and the accepted formats. These are measurements of real files, not a reading of anyone's own file. |
| `lookup_gene` | A short summary of one pharmacogene, the medications its page covers, sources, the page URL and which kinds of DNA file Aimosti reads the gene from. Takes a gene symbol such as CYP2C19, in any case. |
| `lookup_medication` | A short summary of one medication with gene-based guidance, the genes involved, sources, the page URL and which kinds of DNA file Aimosti reads those genes from. Accepts a generic or brand name. |
| `check_medications` | For up to ten medication names, every name sent, in the same order. `found` is true when Aimosti has a reference page for the name, which then carries its key, genes and page URL. `guidelines` lists, gene by gene, any CPIC level and FDA pharmacogenetic table section for the name, page or not. Accepts generic or brand names and nothing else. |
| `lookup_condition` | A short summary of one inherited condition, its gene and inheritance mode, sources and the page URL. Accepts the condition's name, another name it goes by, or its gene symbol. |
| `search_guides` | Up to five guides matching the words of the query in their titles and keys, those matching the most words first: key, title, category and URL. An empty list when none match. |
| `get_guide` | One guide's title, category, one-paragraph verdict, dates and URL, by the key `search_guides` returns. |
| `medication_guidelines` | Every CPIC gene-drug pair for one medication (gene, CPIC level and its meaning, guideline and URL) and every row of the FDA Table of Pharmacogenetic Associations for it (genes, section, affected subgroups). About 300 medications. A miss returns up to five close names. |
| `explain_term` | A plain-language definition of one genetics term as used on DNA reports (gVCF, no-call, star allele, VUS, CPIC level and others), with guides that go further. |
| `how_to_download_raw_data` | Where one DNA company keeps its raw data download, what arrives and which Aimosti report the file gets, with the company's help page as the source. Without `company`, the companies covered. |
| `identify_dna_file` | From a file's first lines (those starting with `#` or `@`, and the column line): the kind of file, its genome build when the header shows it, the vendor and version a chip export names, which Aimosti report it gets and what the measured exports it could be read. Nothing sent is stored. |
| `lookup_rsid` | For one rs number (such as rs4149056) that Aimosti's pages discuss: the gene or region, up to five pages that discuss it, and which kinds of DNA file Aimosti reads that gene from. Takes the rs number alone, never a genotype, and says nothing about what a genotype means. |

## Prompts

| Prompt | What it asks for |
|---|---|
| `check_my_medications` | A medication list screened against CPIC and FDA gene-drug entries, with sources and questions for a doctor or pharmacist. |
| `what_can_my_dna_file_do` | How to get a company's raw data file, what kind of file it is and what it can read. |
| `questions_for_my_doctor` | Plain-language background on one gene and five questions to take to an appointment. |

A lookup whose name or key has no reference page returns a `not_found` error that lists the valid keys.

## API

Every route answers GET and returns JSON.

```
curl https://www.aimosti.com/api/v1
curl https://www.aimosti.com/api/v1/genes
curl https://www.aimosti.com/api/v1/genes/cyp2c19
curl "https://www.aimosti.com/api/v1/search?q=clopidogrel"
```

Resources: `file-types`, `genes`, `medications`, `conditions`, `guides`, `terms`, `raw-data`. A
list returns key, title and URL; a record returns one short summary, its sources and the page URL.
`/api/v1/medication-guidelines/{name}` returns the CPIC and FDA gene-drug entries for one
medication, and `/api/v1/rsid/{rsid}` the pages that discuss one rs number. The API sends no CORS
headers, so call it from a server.

## Terms

Free, fair use: look things up as you need them. Do not bulk-copy or mirror the content, and do not
use it to build a dataset or a competing service. Summaries may be quoted with a link to their
page. The file-reach measurements are published under CC BY 4.0. Nothing here is medical advice,
and it must not be presented as medical advice or as a personal result.

Full terms, what the server logs and the version policy: https://www.aimosti.com/developers

## Citing

Aimosti is listed in the SciCrunch Registry of research resources. To cite it in a paper, use
`Aimosti, RRID:SCR_029469` (https://scicrunch.org/resolver/RRID:SCR_029469). GitHub's "Cite this
repository" button gives the same citation from `CITATION.cff`.

The server and API are listed in bio.tools as Aimosti DNA reference
(https://bio.tools/aimosti_dna_reference), next to the Aimosti report service
(https://bio.tools/aimosti).

## Contact

info@aimosti.com
