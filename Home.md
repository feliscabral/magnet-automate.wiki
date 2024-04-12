Welcome to the magnet-automate wiki!
# Examples

### Tagging Hashes
You can automatically tag results from hash values provided...
| Tag Name  | Definition Name | Operation | Definition Value | Result |
| --------- | --------------- | --------- | ---------------- | ------ |
| Known Documents | `MD5 Hash` | `equals` | `<hash1>, <hash2>, <hash3>` | Creates one tag “Known Documents” and associates all results with tag. |
| Known Documents | `MD5 Hash` | `equals` | `${originalImageFolder}\dates.txt` | Loads list of hashes from dates.txt that resides in the same path as the evidence file, useful for watch folders. List one hash per line. |
| Known Document @value | `MD5 Hash` | `equals` | `<hash1>, <hash2>, <hash3>` | Creates one tag for each hash value “Known Document hashX” and associates all results for each tag. `@value` will be replaced with each value in each tag name. |

### Tagging Emails
| Tag Name  | Definition Name | Operation | Definition Value | Result |
| --------- | --------------- | --------- | ---------------- | ------ |
| Emails from Microsoft | `Sender Name` | `contains` | `@microsoft.com, @northwinds.com` | Creates one tag "Emails from Microsoft" and associates results with tag. |
| Emails from @value | `Sender Name` | `contains` | `@microsoft.com, @northwinds.com` | Creates one tag for each domain value “Emails from x” and associates all results for each tag. `@value` will be replaced with each value in each tag name. |
