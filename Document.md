A Document is the item that is processed.

This could be a law or bill, an End User License Agreement, a Terms of Service, a Privacy Policy, or any other legal or complex document.

Documents can be `sourced` from a e.g. website, a pdf file, a text file, or string content.

Documents are processed to have a structure, interpretations, and may be part of analyses.

## Properties

| Name | Added in step | Type | Notes |
|---|---|---|---|
|`date_collected`| `source` | string (datestamp, required) | date first collected, an ISO8601 formatted date in UTC e.g. 20181101T060000Z |
|`date_modified`| all | string (datestamp, required) | date of most recent modification, an ISO8601 formatted date in UTC e.g. 20181101T060000Z |
|`source_value`| `source` | string (optional) | the document source value e.g. `<a url>` or null for a 'string' (see `content_raw`) |
|`source_type`| `source` | string (media type, required) | the document source type e.g. 'url' or 'file' or 'string' |
|`steps`| all | `Dict[Dict[Dict[str, Any]]]` | As the document is processed, each implementation at each step adds it's name and a datestamp it started |
|`content_raw`| `source` | string (potentially very long, required) | This is whatever the raw source was, most likely a string. |
|`content_structured`| `parse` | `Dict[str, Any]` | This is an object representing the content and structure of the document |
|`interpretations`| `interpret` | `Dict[str, Any]` | This is a map of `interpreter` => `interpretations` |
|`language`| all | string (select from choices, required) | one of the official ISO-639 Language Codes e.g. `en` |
|`country`| all | string (select from choices, optional) | one of the ISO-3166 Country Codes e.g. `au` |
|`regions`| all | list of string (optional) | freeform tags with autocomplete e.g. `qld` |
|`category`|  all | string (select from choices, required) | the type of the document e.g. law, bill, tos, eula, privacy_policy |
|`creator`| all | string (optional) | freeform tags with autocomplete, an arbitrary string of the name or a description of the author / creator of the document e.g. name of a court or parliment |
|`scopes`| all | string (optional) | freeform tags with autocomplete, describing who or what the document applies to e.g. 'qld residents', 'LoL players' |
|`title`| all | string (optional) | title of the document, with autocomplete |
|`description`| all | string (optional) | description of the document |

## Valid `source_type` media types

(more can be added, this should be a table)

- application/json (.json)
- application/x-www-form-urlencoded
- application/xml (.xml)
- application/pdf (.pdf)
- application/msword (.doc)
- application/vnd.openxmlformats-officedocument.wordprocessingml.document (.docx)
- application/vnd.oasis.opendocument.text (.odt)
- multipart/form-data
- text/html (.html, .htm)
- text/xml (.xml)
- text/csv (.csv, .tsv)
- text/plain (.txt)

## Valid `category` choices

(more can be added, this should be a table)

- law
- terms-of-service
- privacy-policy
- end-user-licence-agreement

## Tags

(more can be added, this should be a table)

The tags fields (e.g. regions, creator, scopes) use one many-to-many FK to the tags table per column.

