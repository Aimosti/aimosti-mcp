# Aimosti DNA reference: MCP server and API

A hosted, read-only MCP server and JSON API with short, sourced reference summaries: what consumer
DNA files can read, pharmacogenes, medications with gene-based guidance, inherited conditions and
guides. Free, no account, no key, no sign-in.

- MCP server: `https://www.aimosti.com/mcp` (Streamable HTTP)
- API: `https://www.aimosti.com/api/v1` (OpenAPI document at `/api/v1/openapi.json`)
- Documentation: https://www.aimosti.com/developers

It returns no personal results. It takes no uploads and no genetic data. Every record carries its
sources and a link to the full page on aimosti.com.

This repository holds the connection instructions and the registry entry (`server.json`). The
server is hosted by Aimosti Oy; its source code is not published here.

## Connect

Enter the address exactly as written, with the `www.` prefix. Without the prefix it only
redirects, and some clients stop at a redirect. The server needs no sign-in, so choose the option
for no authentication where a client asks.

**Claude.** On claude.ai, open Customize, then Connectors. Click Add, then Add custom connector.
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

Seven tools, all read only. None accepts a genotype or anything that identifies a person.

| Tool | What it returns |
|---|---|
| `what_a_dna_file_reads` | How much of the Aimosti reference panel one consumer DNA file type was measured to read, by group, with the measurement date. Without `file_type`, the measured file types with their keys, and the accepted formats. These are measurements of real files, not a reading of anyone's own file. |
| `lookup_gene` | A short summary of one pharmacogene, the medications its page covers, sources and the page URL. Takes a gene symbol such as CYP2C19, in any case. |
| `lookup_medication` | A short summary of one medication with gene-based guidance, the genes involved, sources and the page URL. Accepts a generic or brand name. |
| `check_medications` | For up to ten medication names, every name sent, in the same order, with `found` true or false; a found name also carries its key, the genes involved and the page URL. Accepts generic or brand names and nothing else. |
| `lookup_condition` | A short summary of one inherited condition, its gene and inheritance mode, sources and the page URL. Accepts the condition's name, another name it goes by, or its gene symbol. |
| `search_guides` | Up to five guides matching the words of the query in their titles and keys, those matching the most words first: key, title, category and URL. An empty list when none match. |
| `get_guide` | One guide's title, category, one-paragraph verdict, dates and URL, by the key `search_guides` returns. |

A lookup whose name or key has no reference page returns a `not_found` error that lists the valid keys.

## API

Every route answers GET and returns JSON.

```
curl https://www.aimosti.com/api/v1
curl https://www.aimosti.com/api/v1/genes
curl https://www.aimosti.com/api/v1/genes/cyp2c19
curl "https://www.aimosti.com/api/v1/search?q=clopidogrel"
```

Resources: `file-types`, `genes`, `medications`, `conditions`, `guides`. A list returns key, title
and URL; a record returns one short summary, its sources and the page URL. The API sends no CORS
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

## Contact

info@aimosti.com
