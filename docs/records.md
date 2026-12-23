# Family records

## People and relationships · Q7, Q34–48

Every person has a stable UUID independent of names, relationships and file paths. A person may appear in several views of the graph. Editing one record updates all appearances. No universal root is required. Start the first connected family from one person.

- Support incomplete and unnamed relatives, unknown parents and known siblings whose parents are unknown. Never require invented values. Record sex as male, female or unknown. Allow names, dates and sex to be omitted.
- Support given, family, birth and former names, patronymics, nicknames, alternative spellings, languages and name history. Search all variants.
- Partnerships have a type, optional start and end dates and reason for ending. Allow unmarried, same-sex, repeated and successive partnerships, divorce, widowhood and unknown status. Parenthood is independent of partnership.
- Distinguish biological, adoptive, step, guardian and unspecified relationships. Allow more than two parents. Support filtering by relationship type. Shared ancestors and marriages between distant relatives are valid. Self-ancestry is invalid.
- Published relationships express the family's accepted facts. Resolve disagreements through corrections or removal. Detect potential duplicates before submission and during validation. Never merge automatically.
- Support exact dates, month and year, year alone, approximate dates, intervals, before, after and unknown. Preserve precision when sorting, validating, displaying and exchanging dates. Compare only what is known.
- Living, deceased and unknown are explicit states. A death date is optional. Treat unknown as living for privacy. Suggest a status review after 120 years without changing it automatically.
- Calculate age today or at death when possible. Mark estimates and avoid false precision. Display a neutral age such as “86 years” or “86 лет”. Never infer a lifespan from missing dates.
- Calculate kinship between any two people. Show common ancestors, relationship paths and alternatives where relevant.

## Card and biography · Q63–68

Include names, life status, sex, birth and death dates and places, photos, biography, relatives, burial links and permission-aware history. Keep IDs and creation details available for administration. Places support historical and current names and optional coordinates without a map service.

Cause of death has no dedicated field. Families may mention it in the biography. Occupation, education, interests, service and achievements also belong in prose.

Provide a visual editor over restricted Markdown with headings, paragraphs, emphasis, quotes, lists and links. Support @ mentions resolved to stable person IDs. Exclude arbitrary HTML, scripts and external embeds.

## Photos and limits · Q29, Q69–72, Q74.2–6

Correct orientation, preserve proportions, offer portrait cropping, optimize files and generate thumbnails. Strip all metadata from ordinary images. For grave and landmark photos retain only GPS when present, show the coordinates and allow removal. Offer confirmed grave coordinates from a grave photo only. Never infer the grave location from a landmark photo.

Store high-quality optimized copies by default. Explain that originals are discarded. Allow optional original retention on self-hosted installations with explicit handling of sensitive metadata. Never expose raw originals as processed photos.

| Configurable starting limit | Default |
| --- | --- |
| Biography / directions | 10,000 / 5,000 characters |
| Change comment / short field | 1,000 / 255 characters |
| Person photos | 1 portrait and 4 additional photos |
| Grave photos / inline direction photos | 2 / 5 |
| Upload / processed target | 15 MB / 500 KB per photo |
| Longest processed edge | 2,048 px |

Show limits and counters before submission. Enforce server-side limits. Account for retained versions in storage usage. Warn at 80% and 95% of the configured quota. Prevent uploads exceeding capacity while preserving text editing where feasible. Validate defaults against the chosen infrastructure.

## Burial places · Q73–79, Q74.1–4, Q80

One place can serve several people. Editing coordinates or directions updates all linked cards. Keep only the current place in the active card. Previous locations remain subject to history retention.

A burial record is optional. When created it requires a free-text type defaulting to “Grave”, with localized suggestions for family graves, columbaria, mass graves, memorials and scattering sites. Let families enter other descriptions.

Optional fields include cemetery, country, town, address, section, row, plot, coordinates, illustrated Markdown directions, grave photos and last verification date. Allow a photo or cemetery name to be the only known detail beyond the default type.

Accept manual coordinates, map selection, confirmed photo GPS or device location with consent and estimated accuracy. Confirm before saving. Offer copy coordinates, system navigation, Google Maps, Apple Maps and OpenStreetMap. Send only coordinates on explicit action.

Group burial places by country, town and cemetery. Provide a printable PDF for offline visits containing permitted names, grave and landmark photos in order, directions, plot details and coordinates.

## Links, evidence and places (Q271.1–275, Q276–278, Q287–288)

Support several named external URLs per person. Categories cover family trees, archival sources, biographies, memorials and other links. Show all permitted links on cards and a tree-link icon in list and graph. Open in a new tab. Validate URL format locally, leave destination review to administrators through normal approval and never fetch previews or synchronize. Destination authentication is independent. A protected deep link resumes at the requested person after authorized sign-in.

Attach optional, multiple source descriptions and URLs to names, life facts, relationships and burial details. Accept oral testimony. Inherit fact privacy, track revisions, review changes and include sources in exchange subject to format and URL settings.

Keep original place text plus optional modern name, coordinates and any number of searchable aliases. Search all names without automatic translation or external lookups.
