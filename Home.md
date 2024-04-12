Welcome to the magnet-automate wiki!
# Examples

### Tagging Text Strings
Documents, OCR, email bodies, email attachments (antying in the AXIOM Preview Pane) must use the internal `PREVIEW` Definition Name.
| Tag Name  | Definition Name | Operation | Definition Value | Result |
| --------- | --------------- | --------- | ---------------- | ------ |
| Banana | `PREVIEW` | `contains` | `banana` | Creates one tag, "Banana" and associates all results from `banana` |
| Apple | `PREVIEW` | `contains` | `apple` | Creates one tag, "Apple" and associates all results from `apple` |
| Fruits | `PREVIEW` | `contains` | `banana, apple` | Creates one tag, "Fruits" and associates all results from `banana` and `apple` |
| Fruit @value| `PREVIEW` | `contains` | `banana, apple` | Creates two tags, "Fruit banana" and "Fruit apple" and associates all results respectivly. |
| @value | `PREVIEW` | `contains` | `banana, apple` | Creates two tags, "banana" and "apple" and associates all results respectivly. |
| Fruit @value | `PREVIEW` | `contains` | `path\fruits.txt` | Opens the path provided, loads values, creates a tag "Fruit x" for each value and associates all results respectivly. File must contain one value per line. You can bypass creating empty tags if no results are returned by unchecking "Create tag if no results are found." For WatchFolders use `${originalImageFolder}\fruits.txt`|


### Tagging Hashes
You can automatically tag results from hash values provided...
| Tag Name  | Definition Name | Operation | Definition Value | Result |
| --------- | --------------- | --------- | ---------------- | ------ |
| Known Documents | `MD5 Hash` | `equals` | `<hash1>, <hash2>, <hash3>` | Creates one tag “Known Documents” and associates all results with tag. |
| Known Documents | `MD5 Hash` | `equals` | `${originalImageFolder}\hashes.txt` | Loads list of hashes from dates.txt that resides in the same path as the evidence file, useful for watch folders. List one hash per line. |
| Known Document @value | `MD5 Hash` | `equals` | `<hash1>, <hash2>, <hash3>` | Creates one tag for each hash value “Known Document hashX” and associates all results for each tag. `@value` will be replaced with each value in each tag name. |

### Tagging Email by Sendere Name
| Tag Name  | Definition Name | Operation | Definition Value | Result |
| --------- | --------------- | --------- | ---------------- | ------ |
| Emails from Microsoft | `Sender Name` | `contains` | `@microsoft.com, @northwinds.com` | Creates one tag "Emails from Microsoft" and associates results with tag. |
| Emails from @value | `Sender Name` | `contains` | `@microsoft.com, @northwinds.com` | Creates one tag for each domain value “Emails from x” and associates all results for each tag. `@value` will be replaced with each value in each tag name. |

### Tagging Date Ranges
Dates ranges must use the internal Definition Name of `DATE-RANGE` and date values must be separated by the word, "to" for proper parsing of dates.
| Tag Name  | Definition Name | Operation | Definition Value |
| --------- | --------------- | --------- | ---------------- |
| Thanksgiving Weekend | `DATE-RANGE` | `contains` | `2023-11-23T00:00:00Z to 2023-11-26T11:59:59Z` |
| Christmas Day | `DATE-RANGE` | `contains` | `2023-12-25T00:00:00Z to 2023-12-25T11:59:59Z` |
| Christmas Eave and New Year Eave | `DATE-RANGE` | `contains` | `2023-12-24T00:00:00Z to 2023-12-24T11:59:59Z, 2023-12-31T00:00:00Z to 2023-12-31T11:59:59Z` |