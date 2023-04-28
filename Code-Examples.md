# code_search
Queries the code index and returns 10 results by default (maximum is 100).
If the results list is empty, then this indicates that you have reached the end of the available results.

```Python
from pprint import pprint
from searchcode import code_search

for result in code_search(query="soup"):
    pprint(result)
```

## Parameters
* `query` (str) The search query string.
* `page_number` (int) Result page starts at 0 through to 49.
* `per_page` (int) Number of results wanted per page max 100. (defaults to 10).
* `code_sources` (list) A list of source names used as filters.
* `code_languages` (list) A list of programming language names used as filters.

## Returns
A list of code search results, where each result is a dictionary containing metadata about a code file, such as its filename, repository, and lines of code.
> To fetch all results for a given query, keep incrementing 'page_number' until you get a response with an empty results list.
### code_sources
- [x] Google Code
- [x] GitHub
- [x] BitBucket
- [x] Sourceforge
- [x] CodePlex
- [x] Minix3
- [x] Fedora Project
- [x] Seek Quarry
- [x] Tizen
- [x] Gitorious
- [x] Google Android
- [x] GitLab
- [x] Codeberg
- [x] Repo.or.cz
- [x] Sr.ht

***

# code_result
Retrieves the raw data for a code file based on the given code ID.

```Python
from pprint import pprint
from searchcode import code_result

code = code_result(code_id=4061576)
pprint(code)
```

## Parameters
* `code_id` (int) The ID of the code file to retrieve.

## Returns
The raw data for the code file, if the API call is successful.
> The `code_id` parameter accepts the `id` of a code file as returned by a `code_search` result.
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
* `code_id` (int) The ID of the code file to retrieve.

## Returns
A list of related results, where each result is a dictionary containing metadata about a code file, such as its filename, repository, and lines of code.
> The `code_id` parameter accepts the `id` of a code file as returned by a `code_search` result.