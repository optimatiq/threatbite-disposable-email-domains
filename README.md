# Disposable email domains

A daily-updated list of domains used by disposable / temporary mailbox providers, with the
metadata most public lists lack: when each domain was first and last seen, its mail-server
ASN, DNS records and registration date.

Maintained by [ThreatBite](https://threatbite.com/), an identity-signal API by [Optimatiq](https://optimatiq.com/).

[![Domains](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Foptimatiq%2Fthreatbite-disposable-email-domains%2Fmain%2Fmeta.json&query=%24.row_count&label=domains)](meta.json)
[![Built](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Foptimatiq%2Fthreatbite-disposable-email-domains%2Fmain%2Fmeta.json&query=%24.generated_at&label=built)](meta.json)

## Files

| File | What it is | Use it when |
|---|---|---|
| `domains.txt` | one domain per line, lowercase, sorted | you just want to block |
| `domains.csv` | the same domains with metadata, `;`-separated, header row, UTF-8 | you want to score or investigate |
| `meta.json` | build date, covered range, row count | your loader checks freshness before importing |

Columns in `domains.csv`:

| Column | Meaning |
|---|---|
| `domain` | the domain, lowercase FQDN |
| `root` | registrable part as our collector computes it — two labels, so naive for `co.uk`-style suffixes |
| `first_seen` | first time we saw it listed, ISO 8601 |
| `last_seen` | last time we saw it listed, ISO 8601 |
| `registered` | registration date of the registrable domain (RDAP); empty when it could not be resolved |
| `asn` / `asn_type` | ASN of the MX / A / CNAME target when first seen, and its category; empty when unresolved |
| `dns_records` | `A`, `CNAME` and `MX` records when first seen, as a JSON object |

Booleans are `true` / `false`, empty means unknown. Fields containing `;` are quoted.

## Coverage

The list contains domains **first seen at least 14 days before the build date** and **seen
within the last 12 months**. In other words:

- a domain that we discovered in the last 14 days is **not** here yet — it appears once it has
  been listed for two weeks;
- a domain nobody has listed for a year is removed;
- a domain listed for years and still active stays.

Domains discovered in the last 14 days are available through the ThreatBite API — see
[Fresher data](#fresher-data).

The list is rebuilt **every day**. Each build is one commit; its message carries the counts
and the covered range, so the latest commit line above the file list is the current status:

```
2026-09-20: +38 -41 = 61 204 domains (first seen until 2026-09-05, last seen since 2025-09-20)
```

The same numbers, plus a checksum of each file, are in [`meta.json`](meta.json):

```json
{
  "feed": "disposable-email-domains",
  "generated_at": "2026-09-20T06:12:34",
  "build_date": "2026-09-20",
  "first_seen_until": "2026-09-05",
  "last_seen_since": "2025-09-20",
  "row_count": 61204,
  "added": 38,
  "removed": 41,
  "files": {
    "domains.txt": {"bytes": 714869, "sha256": "…"},
    "domains.csv": {"bytes": 4120033, "sha256": "…"}
  }
}
```

Dates are inclusive calendar days; the window is measured from midnight of the build date.

## Usage

```bash
# fetch the plain list
curl -sSL https://raw.githubusercontent.com/optimatiq/threatbite-disposable-email-domains/main/domains.txt -o domains.txt

# is a domain on it?
grep -qx 'mailinator.com' domains.txt && echo disposable
```

```python
DISPOSABLE = set(open("domains.txt").read().split())

def is_disposable(email: str) -> bool:
    return email.rsplit("@", 1)[-1].lower() in DISPOSABLE
```

```sql
-- MySQL: load the CSV for joins
LOAD DATA LOCAL INFILE 'domains.csv' INTO TABLE disposable_domains
  FIELDS TERMINATED BY ';' OPTIONALLY ENCLOSED BY '"' IGNORE 1 LINES;
```

Need a fixed version? Every day's build is a commit; use its hash in the raw URL instead of
`main`.

## What this list is — and is not

- **It is** a list of domains that were offering disposable / temporary mailboxes when we
  looked, plus what we saw about them at the time.
- **It is not** a verdict on any email address. Domains change hands, providers shut down,
  and a legitimate mail host can end up on a public list by mistake. Use it as one signal in a
  signup or risk flow, not as the only reason to reject a user.
- **Matching:** entries are the exact domains as observed. Match the exact domain; if you also
  want to catch subdomains, match the suffix — and treat `root` as a hint, not as the public
  suffix.

## Report a false positive

A legitimate domain on the list? Open an issue with the
[false-positive template](../../issues/new?template=false-positive.md): the domain and what it
actually hosts. We check and answer within seven business days; a confirmed false positive is
gone with the next daily build.

## Fresher data

This list is 14 days behind by design. The same data with hours of lag — plus free-mail
provider detection, phone-number checks and a JSON API — is the **ThreatBite API**:

- website: https://threatbite.com/
- company: https://optimatiq.com/
- on RapidAPI: https://rapidapi.com/optimatiq-optimatiq/api/threatbite-phone-number-validation-optimatiq — free tier, 500 requests/day
- direct access or bulk feeds: [contact@optimatiq.com](mailto:contact@optimatiq.com)

## Licence

[CC BY 4.0](LICENSE). Some entries come from these public lists and stay under their licences; keep
this section with the data when you pass it on:

- [7c/fakefilter](https://github.com/7c/fakefilter): Copyright (c) 2022, 7c, BSD 3-Clause
- [castle/disposable-email-domains](https://github.com/castle/disposable-email-domains): Copyright (c) 2026 Castle, MIT
- [unkn0w/disposable-email-domain-list](https://github.com/unkn0w/disposable-email-domain-list): Copyright (c) 2022 Jakub 'unknow' Mrugalski, MIT
- [wesbos/burner-email-providers](https://github.com/wesbos/burner-email-providers): Copyright 2018 Wes Bos, MIT

The `asn` column includes GeoLite Data created by MaxMind, available from https://www.maxmind.com.

<details>
<summary>MIT licence text</summary>

```text
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

<details>
<summary>BSD 3-Clause licence text</summary>

```text
BSD 3-Clause License

Copyright (c) 2022, 7c
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its
   contributors may be used to endorse or promote products derived from
   this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

</details>
