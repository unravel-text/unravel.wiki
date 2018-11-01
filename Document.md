A Document is the item that is processed.

This could be a law or bill, an End User License Agreement, a Terms of Service, a Privacy Policy, or any other legal or complex document.

Documents can be `sourced` from a e.g. website, a pdf file, a text file, or string content.

Documents are processed to have a structure, interpretations, and may be part of analyses.

## Properties - core

| Name | Added in step | Notes |
|---|---|---|
|`content_raw`| `source` | This is whatever the raw source was, most likely a string. |
|`content_structured`| `parse` | This is an object representing the content and structure of the document |
|`interpretations`| `interpret` | This is a map of `interpreter` => array of `interpretations` |


## properties - metadata

| Name | Available in steps?  | Notes |
|---|---|---|
|`language`|  yes | one of the official ISO-639 Language Codes e.g. `en` |
|`country`|  yes | one of the ISO-3166 Country Codes e.g. `au` |
|`region`|  yes | there are lists, but this is just an arbitrary string e.g. `qld` |
|`date_collected`| no | an ISO8601 formatted date in UTC e.g. 20181101T060000Z |
|`source_value`| no | the document source value e.g. `<a url>` or null for a 'string' (see `content_raw`) |
|`source_type`| no | the document source type e.g. 'url' or 'file' or 'string' |
|`category`|  yes | the type of the document e.g. law, bill, tos, eula, privacy_policy |
|`creator`|  yes | an arbitrary string of the name or a description of the author / creator of the document e.g. name of a court or parliment |
|`scope`|  yes | an arbitrary string describing who or what the document applies to e.g. 'qld residents', 'LoL players' |