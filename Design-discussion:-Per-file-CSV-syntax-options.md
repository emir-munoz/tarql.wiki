# Options for per-file CSV options and metadata

This is a design discussion document that captures a design decision process.

The issue is that our only workable interface for specifying CSV file metadata (delimiters, encoding, presence/absence of header with column names, …) is the CLI. This gives rise to two problems:

1. The settings are for all files, even if we could have multiple files with different requirements.
2. This doesn't work for the use case where a Tarql mapping is treated as a self-contained document. In that case, metadata needs to be contained in the mapping.

The first of these is probably a minor problem in practice, but the second is a bummer, as the self-contained use case is quite an important part of the vision for Tarql.

## Option: an assembler-like metadata file
One option would be to change what we consider the top-level file or syntax for a Tarql mapping. Currently, it's a file in a slightly customised SPARQL syntax. How about making it an RDF (that is, Turtle) file?

That file could contain metadata for any referenced CSV files, simply in the form of RDF statements.

It could contain references to one or more separate .sparql (or call it .tarql) files. But we could also simply embed them into the Turtle file as multi-line literals. In that case, we should make prefix inheritance work.

Major advantages:

- Extensible; solves our metadata/annotation problem once and for all.
- Can be combined with other Turtle environments, such as Pubby, R2RML, and Jena assemblers.

Major disadvantages:

- Requiring multiple files and syntaxes. Takes us away from Tarql's current conceptual simplicity.
- Implementation would be a pain. A week of work? Three days minimum.

Is there a smaller, cheaper solution that takes us in the right direction?

## Option: abusing fragment identifiers
We could make up a fragment identifier notation to be used with the URLs of CSV files:

`<file.csv#encoding=utf-8;header=absent;delimiter=%08>`

Advantages:

- Straightforward implementation
- Easy to use
- Very compact, limited-impact notation

Disadvantages:

- Clashes with official identifier syntaxes for CSV (and, down the line, Excel)
- Doesn't really work with filenames on the CLI (because filenames don't have fragment identifiers)
- Is, conceptually, an abuse of SPARQL semantics and of web architecture

## What does web architecture say?

All these metadata fields could be parameters on the media type, but don't belong into the URL. They are metadata.

The problem is that it's usually not the *file publisher* who provides the metadata in our use cases, but the *mapping author*. It could thus be seen as link metadata.

So, the web architecture friendly way would be:

`<file.csv>;encoding=utf-8;header=absent;delimiter=%08`

Or perhaps even:

`<file.csv>;type="text/csv;encoding=utf-8;header=absent;delimiter=%08"`

But now that's quite a mouthful…

## Decision

The pseudo-fragment approach is simple, compact, and easy to implement. Since we don't have a comparable alternative that can be implemented easily without changing SPARQL syntax, we will go with it, and live with the fact that it isn't exactly the intended purpose of fragment identifiers.