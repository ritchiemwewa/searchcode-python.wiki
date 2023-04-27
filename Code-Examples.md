# code_search
Queries the code index and returns results that match the specified query

```Python
from pprint import pprint
from searchcode import code_search

for result in code_search(query="soup"):
    pprint(result)
```
The *code_search* function returns 10 results per page by default, this can be changed in the *per_page* parameter (the maximum setting is 100).

***

## Parameters
* `query` search term
* `page_number` result page starts at 0 through to 49
* `per_page` number of results wanted per page. Maximum is 100 (defaults to 10)
* `code_sources` allows filtering to sources supplied by return types. Supply a list to filter to multiple sources.
### code_sources
* ...


