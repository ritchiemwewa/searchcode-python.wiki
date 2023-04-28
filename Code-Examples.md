# code_search
Queries the code index and returns results that match the specified query
The *code_search* function returns 10 results per page by default, this can be changed in the *per_page* parameter (the maximum setting is 100).

```Python
from pprint import pprint
from searchcode import code_search

for result in code_search(query="soup"):
    pprint(result)
```

## Parameters
* `query` (str) search term.
* `page_number` (int) Result page starts at 0 through to 49.
* `per_page` Number (int) of results wanted per page. Maximum is 100 (defaults to 10).
* `code_sources` (list) Allows filtering results to specified sources.
* `code_languages` (list) Allows filtering results to specified languages.

### code_sources
* Google Code
* GitHub
* BitBucket
* Sourceforge
* CodePlex
* Minix3
* Fedora Project
* Seek Quarry
* Tizen
* Gitorious
* Google Android
* GitLab
* Codeberg
* Repo.or.cz
* Sr.ht

***

# code_result
Returns the raw data from a code file given the code id.

```Python
from pprint import pprint
from searchcode import code_result

code = code_result(code_id=4061576)
pprint(code)
```

## Parameters
* `code_id` (int) Code ID from a code file which can be found as the id in a code_search result.

***

# related_results
Returns an array of results given a searchcode unique code id which are considered to be duplicates.

```Python
from pprint import pprint
from searchcode import related_results

for result in related_results(code_id=4061576):
    pprint(result)
```

## Parameters
* `code_id` (int) Code ID from a code file which can be found as the id in a code_search result