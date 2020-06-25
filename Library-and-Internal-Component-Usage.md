### Library Usage

Since this library can be installed as a module, the findCDN program can be called from and implemented in your own project allowing you to take advantage of the CDN detection power of findCDN. Simply import into your project and pass your list of domains you wish to analyze. In return, you will receive a json of only domains with a CDN or all domains depending on the option you choose. The status bar and output file options are also allowed too if you wish to utilize those utilities in the tool. 

The format is as follows:

```python
findCDN.main(
    domain_list: list,
    output_path: str = None,
    verbose: bool = False,
    all_domains: bool = False,
    pbar: bool = False,
    double_in: bool = False,
    threads: int = None)
```

#### Example

```python
import findCDN
import json
import sys

domains = ['google.com', 'cisa.gov', 'censys.io', 'yahoo.com', 'pbs.org', 'github.com']
resp_json, cnt = findCDN.main(domains, output_path="../output", double_in=True, threads=23)

dumped_json = json.loads(resp_json)

for domain in dumped_json['domains']:
  print(f"{domain} has CDNs:\n {dumped_json['domains'][domain]['cdns']}")
```

### Inner-Component Usage

If you wish to use inner libraries individually, the following will describe how to use each one:

#### findCDN

**Method to Use:** `main()` --> `findCDN.main()`

**Parameters:** 

Required:

* ```python 
  domain_list: List[str]
  ```

Optional:

* ```python
  output_path: str 
  ```

* ```python
  verbose: bool
  ```

* ```python
  all_domains: bool
  ```

* ```python
  pbar: bool
  ```

* ```python
  double_in: bool
  ```

* ```python
  threads: int
  ```

**Returns:**

* JSON string of domains with CDNs (str)
* Count of jobs completed (int)

#### cdnEngine

**Method to Use:** `run_checks()` --> `findCDN.cdnEngine.run_checks()`

**Parameters:**

Required:

* ```python
  domains: List[str]
  ```

Optional:

* ```python
  pbar: bool
  ```

* ```python
  verbose: bool
  ```

* ```python
  threads: int 
  ```

* ```python
  double: bool
  ```

**Returns:**

* ```python
  Tuple[List[detectCDN.Domain], int, int] # List of domains, count of jobs, error code
  ```

#### detectCDN

**Parameters For Classes:**

* Domain
  Required:

  * ```pythn
    url: str
    ```

  Optional:

  * ```python
    ip: List[str]
    ```

  * ```python
    cnames: List[str]
    ```

  * ```python
    cdns: List[str]
    ```

  * ```pythnon
    cdns_by_name: List[str]
    ```

  * ```python
    namsrvs: List[str]
    ```

  * ```python
    headers: List[str]
    ```

  * ```python
    whois_data: List[str]
    ```

* cdnCheck 
  No parameters required

**Usage:**

After defining a `cdnCheck` object, pass the `Domain` object like so:

```python
d = detectCDN.Domain("domain.com")
c = detectCDN.cdnCheck()

# Checks are done and maintained in domain object
c.all_checks(d)
```

