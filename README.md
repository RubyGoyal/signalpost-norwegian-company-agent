# Signalpost: Norwegian company profiles with evidence

Signalpost researches Norwegian companies and shows where every fact comes from. Give it an organisation number and it returns a profile built from the official Brønnøysund registers, NAV's job feed and the company's own verified website. Every fact carries its source link, where in the source it was found, and when it was read.

**Live demo:** [signalpost-g4p5.onrender.com](https://signalpost-g4p5.onrender.com) (free plan, so the first page after a pause can take up to a minute)

## The problem

Company research tools often mix up a subsidiary with its parent, show job ads that have closed, or state facts nobody can trace. Someone checking a company needs to know that a fact is about *this* company, that it is current, and where to confirm it.

## Product decisions

| Decision | Why |
|---|---|
| Fixed rules, no AI model | The same input gives the same answer, every fact can be traced, and a run costs $0 |
| Missing is never a guess | When a source holds nothing or cannot be read, the profile says so instead of filling the gap |
| A website must prove it belongs to the company | Registered websites are often a parent's, a chain's or a brand's. Those are left out, with the reason given |
| Leave out rather than risk a wrong match | A social account that might be the parent group's is not published |
| Every job ad is opened before it is listed | Old listings and "no open positions" pages never appear as live openings |
| Changes are tracked | A re-run reports what is new, changed or removed, and a source outage never shows up as a removal |

## Results

| Check | Result |
|---|---|
| Scale | 1,000 of 1,000 companies completed in 360 seconds, with 60,261 facts, each with its evidence (3 November 2026) |
| Refresh | An immediate re-run reported no false removals |
| Accuracy, checked by hand | Ruby Goyal opened the sources for 52 published items from 16 companies. Of the 43 she could judge, 40 were right: every website, social account and news post, and 3 of 6 job decisions |
| Accuracy, cross-checked by Claude | 49 of the same 52 items right, 2 wrong (both since fixed), 1 unclear. The two checks agree on 40 of the 42 items both judged |
| Live app | An outside QA agent (Momentic) found 10 issues, all fixed. A second run confirmed 9; the tenth shows only when a source changes and is covered by an offline test |
| Offline tests | 158 checks |

The errors each check found became new rules and tests. The full evidence is under [Tests](#tests).

## Run it

Requires Node.js 22.12 or later.

```bash
npm ci
npx tsx agent/run.ts <input-file> out
```

- **Input:** a file of organisation numbers in `.txt`, `.csv`, `.tsv`, `.jsonl` or `.json` format, optionally `.gz`.
  - JSON records may use `organisation_number`, `organisasjonsnummer`, `orgnr`, `org_number`, `organizationNumber` or a similar name; failing that, the record's 9-digit value is used. A parent organisation number field is never used.
  - In a CSV with a header row, the organisation-number column is found by name.
  - `923 609 016`, `923.609.016` and `NO923609016MVA` are all read as `923609016`. Duplicates are merged.
  - No row is dropped silently: a value with digits that is not a valid organisation number gets its own `failed` envelope (`invalid_organisation_number`). Only rows with no digits (headers, blank cells) are skipped, and they are counted in the run report.
- **Output:**
  - `out/envelopes.jsonl`: exactly one terminal envelope per input organisation number, in input order.
  - `out/run-report.json`: counts by state, requests, runtime (p50/p95) and cost, plus a `quality` section (what was published and left out, and integrity checks; see below).
- **Stdout:** a single JSON line summarising the run. Progress goes to stderr.
- **Shortcut:** numbers can be passed directly, for example `npx tsx agent/run.ts 923609016,984851006 out`.

Optional flags and environment variables:

| Flag | Env var | Default | Purpose |
|---|---|---|---|
| `--concurrency` | `SIGNALPOST_CONCURRENCY` | 8 | Parallel registry requests |
| `--max-requests` | `SIGNALPOST_MAX_REQUESTS` | 20000 | Hard cap on registry requests per run (NAV and websites have their own caps) |
| `--deadline-seconds` | `SIGNALPOST_DEADLINE_SECONDS` | off | At this time, unfinished companies are written as `failed`, so no row is ever missing |
| `--state-dir` | `SIGNALPOST_STATE_DIR` | `.signalpost-state` | Previous snapshots used for refresh |
| `--run-id` | `SIGNALPOST_RUN_ID` | timestamp | Run identifier written into every envelope |
| `--jobs` | `SIGNALPOST_JOBS` | on | `off` skips the NAV job feed |
| `--jobs-days` | `SIGNALPOST_JOBS_DAYS` | 60 | How many days of NAV job feed to read |
| `--web` | `SIGNALPOST_WEB` | on | `off` skips the company-website step (reported as not checked) |
| | `SIGNALPOST_WEBSITE_BUDGET_MS` | 30000 | Time budget for one company's website step |
| | `SIGNALPOST_JOBS_DETAIL_BUDGET_MS` | 300000 | Time budget for reading every active NAV ad |

## Running from a Python environment

The agent is TypeScript and normally runs with Node. For a setup that has `uv` or `pip`
but no Node, the repository also installs as a Python package: `pyproject.toml` declares
[`nodejs-wheel-binaries`](https://pypi.org/project/nodejs-wheel-binaries/), which ships the
official Node and npm binaries from PyPI. The agent's own code is unchanged by this.

From an empty virtual environment:

```bash
uv venv && uv pip install .          # or: python -m venv .venv && .venv/bin/pip install .
signalpost examples/sample-orgnrs.txt out
```

The run command installs the Node dependencies once (`npm ci`), then runs
`npx tsx agent/run.ts <input-file> <out-dir>`, the same command as above, and passes every
argument through, so the agent's own options work unchanged. Two extra commands help check the
install without a full run: `signalpost --selftest` runs the offline checks, and
`signalpost --where` prints the checkout and the Node version. If the package is installed from
outside the checkout, set `SIGNALPOST_REPO` to it.

Checked on a clean machine with no Node on `PATH`: the install step, all 158 offline checks, and
a live run all pass this way.

## What each envelope contains

| Part | Contents |
|---|---|
| `organisation_number`, `input_index`, `state` | Overall state: one of `available`, `not_available`, `blocked`, `not_applicable`, `ambiguous`, `failed` |
| `legal_identity` | Legal name, organisation form and registry status, matched on the exact organisation number |
| `availability` | State and reason per field family (see below). A source that was checked and returned nothing is distinguished from one that was not checked. |
| `claims` | One per fact: `field`, `value`, `unit`, `reporting_period`, `source_date`, `retrieved_at`, `evidence_ids` |
| `evidence` | Source URL, source class (`official_registry`, `official_job_board` or `company_owned`), `claim_span` (the JSON path in a register response, or the exact text or link on a company web page), retrieval time, SHA-256 of the source response, reporting period |
| `source_snapshots` | Every request: URL, HTTP status, retrieval time, content hash, licence |
| `summary` | Starts with an "at a glance" line: organisation form, place, industry, employees, latest revenue and its change on the previous year, hiring, website. Next comes "What's new": every dated fact from the past 12 months, newest first. Then what the company does, size, people, locations, status, website and profiles, hiring, registry activity, website news, what changed, and what is unknown. Each statement links to its evidence. |
| `changes` | Material changes since the previous run (`new_value`, `changed_value`, `removed_value`) with before and after values and the previous evidence |
| `refresh` | `cold_start` or `previous_run`, the previous run ID and date, the same change list, and the number of unchanged claims |
| `run`, `operations`, `errors` | Run ID and timing, requests used, third-party cost ($0), and any source errors |

**Field families covered:**
- Legal identity: legal name, form, founded and registration dates, share capital, former names
- Registered and postal address
- Industry: NACE codes, sector and registered purpose
- Employees
- Status flags: bankruptcy, liquidation, forced dissolution, deletion, registry notices
- Roles: CEO, board, auditor, accountant and others
- Locations: active sub-units with address and employees
- Annual accounts: revenue, operating profit, profit before tax, annual result, assets, equity, liabilities, audited flag, latest filed year
- **Official website:** the company's own website: the one registered in Enhetsregisteret, or one found through the registered email domain or a domain spelled from the legal name. It is published only after the site proves it is this company's own, not a parent group's, chain's or brand's site (see rules).
- **Company-owned profiles:** LinkedIn, Facebook, Instagram, X, YouTube and TikTok accounts that the verified website links to and whose handle is this company's name (or that the company registered as its website)
- Contact points: registered company email and phone, plus role email addresses (post@, salg@ ...) and the main phone number from the verified website's own domain (never staff members' own details, and nothing for sole proprietorships)
- Group structure
- **Hiring:** active job ads from NAV's job vacancy feed (arbeidsplassen.no), attached when the ad's employer organisation number is the company or one of its registered sub-units (including ads posted under a brand name). Also single job ads linked from the verified website's careers page, when the ad names this company as the hiring organisation.
- **Public activity:** the registry's dated change log since 2025, for example "annual accounts filed: 2025", "employee count updated", "business address changed". Also dated posts from the verified website: its news page, the posts its homepage shows, and its own news feed.

## Rules the agent follows

- **Exact identity.** Every Brønnøysund register is queried by the exact organisation number, after a modulus-11 check, so facts cannot attach to a namesake, parent or subsidiary. NAV job ads and websites are attached only after their own evidence confirms the organisation number or the exact company (see below).
- **No invented values.** A value is published only if the register holds it. If a register cannot be reached after retries, that family is `failed` and has no claims. If the identity lookup fails, the company is `failed` with zero claims.
- **Missing is not zero.** An employee count is published only when the register says one is registered. Accounts figures are published only when present in the filing, and always with their reporting period.
- **Idempotent refresh.** Claim and evidence IDs come from content hashes, so re-running on the same data produces the same IDs and zero changes. Real changes record before and after values and keep the previous evidence. A source outage, an unreachable website or a skipped step never shows up as removed facts. A website published before that does not answer on a re-run is not published that day and is not reported as removed; it is reported only when a check shows the site is no longer the company's own or the register stops listing it. Its news posts are kept too, so they do not come back as "new" when the site answers again. A website check that ends without a verified site because a site or an address lookup did not answer in time gets a second look in the same run, after the failure is forgotten: a site is often slow only on its first visit. Job ads from a careers page are reported as closed only when the careers page and every ad it leads to were read; if a job list or an ad could not be read, or the time budget ran out, the earlier openings are kept as they were.
- **Personal data minimisation.** Role holders' names are published (they are public register data). Birth dates are not. Job ad contact persons are never published, and contact details of sole proprietorships are left out.
- **Hiring by organisation number.** Every active NAV ad's detail record is read once per run and indexed by the employer's organisation number, so an ad posted under a brand name is still found and a namesake employer never matches. If that read cannot finish in its time budget, the remaining ads are picked by employer name and still confirmed by organisation number.
- **A website is a claim only after proof, even when the registry lists it.** Candidate sites (registered website, registered email domain, domains spelled from the legal name) are only guesses. A site is published as the company's own when it shows the company's organisation number, or when it carries the company's exact name and (for name-spelled domains) also the registered phone number or street address. Registries often list a parent group's, chain's or brand's site, so a registered website is not published when:
  - it shows another company's organisation number (a chain or parent site);
  - it presents several companies, by organisation number or by name (a group site naming this company among its members is `ambiguous`);
  - it shows neither this company's name nor its organisation number (a brand site);
  - it is parked, does not answer, or is a directory listing. A social page registered as the website is published as a profile instead.
  The reason is given in the availability and in the summary. A registered website that cannot be read this time (robots.txt, bot protection or an outage) is kept only when its domain carries the company's name. A registered address that is a page on a larger site (`group.no/companies/this-one`) is verified as that page, and nothing else on that domain (news, jobs, emails) is used.
- **Profiles only for this exact company.** Footer links often belong to the parent group, a sister company, the web agency or the website theme. A profile is published only when its handle is the company's legal name (give or take the legal form, a country word such as "norge", or digits), or the name of the company's own verified domain (its brand, as "agropumper" on agropumper.no). When that domain name is not a word of the legal name ("ikskole" on ikskole.no for Indre Kåfjord barne- og ungdomsskole), only the exact same handle counts, and never a site builder's name ("wixsite"). A long name may drop one word in its handle, but never its place or country word, so a national body's account is not a local unit's. The domain rule is not used for a sole proprietorship (its domain is usually the owner's name, so such an account is the owner's personal profile), on a page of someone else's site, for a domain with a group word, for a country arm, region or city unit ("Certego Norge AS" on certego.no), on a site that says it is part of a group, or when another company named on the site carries the brand ("Treteam AS", "Treteam Holding AS"). A handle that adds a group word or another name ("kappagruppen", "alpha-eiendom") is left out, and so is any link whose text or icon label names a group or another company. Share buttons and personal profiles are ignored.
- **Contacts without personal data.** Email links are taken only on the site's own domain and only for role addresses (post@, salg@, kundeservice@ and similar), never a staff member's own address. Only the site's main phone number is taken.
- **News means real, dated posts.** A post is published only with its publish date, read from the post's own block on the news page or the homepage (never a neighbour's), its structured data (`datePublished`), or the site's own feed (RSS `pubDate`, Atom `published`): the one it declares or, when it declares none, the standard address of the common site builders (WordPress `/feed/`, Wix `/blog-feed.xml`). Feed `lastBuildDate` and `<updated>` are never used, and comment feeds, product feeds and posts on other sites are left out. Dates marked as updated or modified (`dateModified`, "Oppdatert", "Sist endret", `class="updated"`) are never used as publish dates. Menu and paging links ("Se flere nyheter", "Alle artikler", "Nyhetsarkiv"), category, tag and archive pages, product pages, and a web shop's "Nyheter" page of new products are not news. Nor is the sample post a new site comes with (WordPress's "Hello world!", "Hei, verden!"), or gambling spam injected into a hacked blog ("casino", "cassino", "jugador"), except for a company in gaming. A post whose address carries a date (/2026/03/27/...) is left out when a card shows a different date, except a WordPress date address at the root of the site, which is the publish date itself: the post is dated by it.
- **Jobs are single, live ads for this company.** A careers landing page is not a job, unless the page is itself one job ad: one heading saying this company ("Vi", its name or its site's name) is hiring for a role, job-ad details such as the position size or how to apply, and an application deadline that has not passed ("FOD søker deltidsmedarbeider til kattehuset og kennelen ... Søknadsfrist: 13/11"). A staffing agency's ad for a client, an open application or a page with several such headings is not. Openings come only from single ads: NAV ads matched by organisation number, ads on the company's career site at a recruiting platform, including the ads on a company's Jobylon list that its careers page links to (each ad is read and must name this company as the hiring organisation, in its structured data or, where there is none, in the ad's own title), and structured `JobPosting` data that links to its own ad and names this company. Every ad page is opened and must show a live opening: it names the job, does not say the position is closed or that there are no openings, and does not redirect back to a list. A careers page that says there are no open positions gives no openings at all. Search links (NAV, FINN), list pages, the parent's or a sister company's vacancies, open applications, and expired or undated postings are left out. A posting without an end date that is more than 120 days old is left out too, unless the employer's own live job list (Jobylon) still carries it: "apply as soon as possible" ads stay open for months.
- **No press search.** News comes only from the company's own verified website. A search of news media by company name was tested: the only free news search that runs without a key (GDELT) found nothing for Barnekreftforeningen, a well-known national charity, over six months, and the other test queries failed. Most companies in the register are small, so a name search would return little, and what it returned would include namesakes, which breaks the exact-identity rule. Paid news APIs need keys, and this agent needs none.
- **History is not removed.** Registry events are history, so they are never reported as removed. A job ad that goes inactive is removed from the profile and recorded as a change, as NAV's terms require.

## Sources, rights and outbound policy

| Source | Endpoint | Licence |
|---|---|---|
| Enhetsregisteret (entities) | `https://data.brreg.no/enhetsregisteret/api/enheter/{orgnr}` | [NLOD 2.0](https://data.norge.no/nlod/en/2.0) |
| Enhetsregisteret (roles) | `https://data.brreg.no/enhetsregisteret/api/enheter/{orgnr}/roller` | NLOD 2.0 |
| Enhetsregisteret (sub-units) | `https://data.brreg.no/enhetsregisteret/api/underenheter?overordnetEnhet={orgnr}` | NLOD 2.0 |
| Regnskapsregisteret (accounts) | `https://data.brreg.no/regnskapsregisteret/regnskap/{orgnr}` | NLOD 2.0 |
| Enhetsregisteret (change log) | `https://data.brreg.no/enhetsregisteret/api/oppdateringer/enheter?organisasjonsnummer={orgnr}` | NLOD 2.0 |
| NAV job vacancy feed | `https://pam-stilling-feed.nav.no/api/v1/feed` and `/api/v1/feedentry/{uuid}` | [NAV API terms](https://arbeidsplassen.nav.no/vilkar-api): ads may be republished; inactive ads must be removed |
| Company-owned websites | The company's own homepage, up to three contact, about or terms pages, its news and careers pages, its news feed (declared, or at the standard address), and up to ten single job ads its careers page links to (on its own site or a recruiting platform such as Teamtailor, Jobylon, Webcruiter or Jobbnorge) | Public pages read once per run; [robots.txt](https://www.rfc-editor.org/rfc/rfc9309) honoured; only facts about the company itself are published |

**Registers and NAV.** Requests to these APIs go only to `data.brreg.no` and `pam-stilling-feed.nav.no`, over HTTPS. Any other host or a redirect off those hosts is refused in code (`ALLOWED_HOSTS` in `agent/brreg.ts`). Registry requests are rate-limited (default 8 concurrent) with retries and backoff on 429 and 5xx responses. Each company needs 5 or 6 registry requests: entity, roles, accounts, sub-units and change log.

**NAV job feed.** Read once per run, in the background while companies are researched: every entry modified in the last 60 days (about 120 pages), then the detail record of every active ad (about 9,000, by a separate client at 12 concurrent requests). Both steps are time-boxed. If the index is not ready, job postings are reported as `failed`, never guessed. `SIGNALPOST_JOBS=off` skips it, and job postings are then reported as not checked.

**Company websites: safe URL handling** (`agent/web.ts`). Because these hosts are not known in advance, every request passes a public-URL guard:
- Only `http` and `https`, default ports, and no credentials in the URL.
- The host must resolve, and every address must be public. Loopback, private, link-local (including cloud metadata addresses), carrier-grade NAT, multicast and reserved ranges are refused. This is checked again on every redirect hop (at most 4).
- `robots.txt` is honoured. A missing file allows access; one that cannot be fetched counts as a full disallow.
- Only HTML pages and the site's own news feed are read, at most 1.5 MB per page and 8 seconds per request. A company gets at most a few pages and 20 seconds in total.
- Social platforms, directory sites and FINN are never crawled.
- A start-of-run probe and a circuit breaker turn the step off if the public web is unreachable. It is then reported as not checked, never as "no website".
- Requests identify the agent with a `User-Agent` that links to this repository.

## Quality report in every run

`run-report.json` has a `quality` section, and stderr ends with `quality checks passed` (or the number of issues):
- **Checks** (all should be 0): claims without evidence in their envelope, evidence without a source URL, retrieval time or content hash, duplicate claim IDs, website facts in an envelope whose website is not verified, news posts without a publish date, website job ads without a hiring organisation, summary statements citing missing evidence, and failed envelopes with claims.
- **What was published:** claims by field family and by source class (official registry, official job board, company-owned), websites by how they were verified, and the profiles, dated news posts (and how many came from feeds), job ads, role email addresses and main phone numbers taken from company websites.
- **What was left out and why:** websites not published, counted by reason (for example `registered_website_belongs_to_another_entity`).

## Models, APIs, cost and secrets

- **Models:** none. No LLM or paid API is used; all sources are free public APIs.
- **Third-party cost per run:** $0.
- **Caches:** no external cache. The only stored data is the local `.signalpost-state/` folder with each company's previous snapshot, used to detect changes on refresh. Delete it for a cold start.
- **Expected runtime:** about 5 to 6 minutes for 1,000 companies, website step included (299 to 365 seconds across five runs on GitHub-hosted runners, 2 and 3 November 2026). Registry research and the website step run in parallel with the NAV read. `--deadline-seconds` guarantees a complete file within any budget.
- **Secrets:** none required. NAV's job feed uses its published public token, fetched at run time from `https://pam-stilling-feed.nav.no/api/publicToken`; a NAV-issued token can be supplied instead with `SIGNALPOST_NAV_TOKEN`. No keys are stored or logged. `.env*` files are git-ignored.
- **Dependencies:** pinned in `package-lock.json`, installed with `npm ci`. Runtime: `tsx` (MIT). Web app: `express`, `react`, `vite`, `tailwindcss`, `lucide-react` (MIT / ISC).

## Tests

```bash
npm run test:agent                    # offline self-test
npm run check:signalpost              # type check + offline self-test
npm run check:signalpost-showcase     # builds the web app
npm run check:signalpost-live         # live run on 10 well-known companies (examples/sample-orgnrs.txt)
```

### Hand check

Ruby Goyal checked 52 items from 16 companies on 3 November 2026, opening each source herself, without the agent's code or Claude's verdicts. Twelve companies were drawn at random; the other four were picked because the agent had read their careers pages.

| Source | Items | Right | Wrong | Can't tell | Right, of those judged |
|---|---|---|---|---|---|
| Site | 16 | 16 | 0 | 0 | 100% |
| Social | 11 | 9 | 0 | 2 | 100% |
| News | 18 | 12 | 0 | 6 | 100% |
| Jobs | 7 | 3 | 3 | 1 | 50% |
| All | 52 | 40 | 3 | 9 | 93% |

- **Jobs were the weak spot.** One company's live ads were missed because a script fills in its job list (fixed since). One careers page changed after the run. One list holds only open applications, which the agent leaves out on purpose.
- **Can't tell** covers accounts behind a login, posts whose page shows no date, and a job list that did not display.
- Three more misses from her notes are fixed, each with an offline test.

Every mark is in [`examples/hand-check-v5.json`](examples/hand-check-v5.json). To draw such a sample from any run: `npx tsx scripts/handcheck-sample.ts out/envelopes.jsonl handcheck-sample.json 15`.

### Cross-check by Claude

Claude checked the same 52 items on 2 November 2026 by opening each source, without the agent's code. This is a model's check, kept separate from the hand check.

| Source | Items | Right | Wrong | Can't tell |
|---|---|---|---|---|
| Site | 16 | 16 | 0 | 0 |
| Social | 11 | 10 | 1 | 0 |
| News | 18 | 18 | 0 | 0 |
| Jobs | 7 | 5 | 1 | 1 |

Both errors are fixed: a sole proprietor's private account published as the firm's, and the missed job ads above. Details are in [`examples/cross-check-v5.json`](examples/cross-check-v5.json).

### QA of the live app

Momentic's QA agent used the deployed app as a visitor would, with no access to the code: look-ups, full profiles, re-checks, filters, export, compare, keyboard use and a phone screen. It found 10 issues, such as an internal code shown on the Hiring tile, registry dates that moved by one day, a broken link and sideways scrolling on phones. All are fixed. Details are in [`examples/qa-run-v5.json`](examples/qa-run-v5.json).

### Full live runs

The "Full live run" workflow in the Actions tab installs the agent on GitHub's servers, runs the offline checks, runs it on 1,000 real companies, then runs it again to look for false changes. Results from 2 and 3 November 2026:

| | Run 1 (`ffcba6e`) | Run 2 (`a44e21b`) | Run 3 (`0788c6e`) | Run 4 (`64ce675`) | Run 5 (`71ce6e9`) |
|---|---:|---:|---:|---:|---:|
| Envelopes `available` | 1,000 of 1,000 | 1,000 of 1,000 | 1,000 of 1,000 | 1,000 of 1,000 | 1,000 of 1,000 |
| Facts, all with evidence | 60,254 | 60,253 | 60,262 | 60,232 | 60,261 |
| Quality checks | all passed | all passed | all passed | all passed | all passed |
| Runtime | 312 s | 299 s | 314 s | 365 s | 360 s |
| Website checks that could not finish | 36 | 32 | 14 | 22 | 8 |
| Changes flagged by an immediate re-run | 14 | 22 | 1 | 28 | 15 |

- **Coverage in run 5, by companies:** legal identity, status and group structure 100%; annual accounts 99.9%; address, industry and roles 99.6%; sub-units 75%; contact points 39%; employee count 14.8% (most small companies register none); verified or registered website 12.6%; company-owned profiles 4.6%; dated news for 19 companies; job ads for 5.
- **Fixed between runs:** a new site's sample post read as news, slow sites reported as removed, and job ads reported as closed when the list could not be read in time.
- **Run 5's 15 changes** are additions from two sites that only answered on the second visit.

Details are in [`examples/full-run-v5-report.json`](examples/full-run-v5-report.json). Earlier live tests are in the other reports in [`examples/`](examples).

To test on a random sample of real companies:

```bash
npx tsx scripts/sample-batch.ts 100 examples/smoke-100.txt
npx tsx agent/run.ts examples/smoke-100.txt out
```

### What the offline tests cover

The 158 checks run against simulated registry, NAV and website responses:
- **Input and output:** one row per input, unusual file formats, invalid numbers, a deadline close-out
- **Facts:** no invented values when a source fails, missing is not zero, every claim has evidence
- **Refresh:** identical re-runs, real changes detected, no false removals during an outage
- **Websites:** group, chain, brand, parked and namesake sites left out; private addresses never contacted; robots.txt respected
- **Profiles and contacts:** parent, sister-company and web-agency accounts left out; no staff members' personal details
- **News:** real posts with a publish date only
- **Jobs:** single, live ads for this exact company only

## Web app

**Live demo:** [signalpost-g4p5.onrender.com](https://signalpost-g4p5.onrender.com) (free plan, so the first page after a pause can take up to a minute).

**Online, no install, your own copy:** [deploy it on Render's free plan](https://render.com/deploy?repo=https://github.com/RubyGoyal/signalpost-norwegian-company-agent) (`render.yaml`). The build runs the agent on the 10 sample companies, so the Batch results page has data. A free service sleeps when unused, and its first page after a pause can take up to a minute.

**On your own computer:**

```bash
npm run dev        # http://localhost:3000
```

- **Look up:** any organisation number, with every fact linked to its source and a "Re-check registry" button that shows changes.
- **Batch results:** browse `out/envelopes.jsonl` with filters, export, and side-by-side compare of up to three companies.
- **How it works:** sources, rules and the current commit.

**Data for other websites:** the "Site data" workflow runs the agent every day on the companies in `site/companies.txt` and publishes small JSON files (one list, one file per company, every fact with its source links) on the `site-data` branch, readable straight from a browser. The format is in [`site/README.md`](site/README.md).

## License

The code is released under the [MIT License](LICENSE). The data the agent collects keeps its own terms: the Brønnøysund registers under [NLOD 2.0](https://data.norge.no/nlod/en/2.0), NAV job ads under the [NAV API terms](https://arbeidsplassen.nav.no/vilkar-api), and company websites as their owners publish them (see "Sources, rights and outbound policy").

## Project layout

```
agent/run.ts       batch runner
agent/input.ts     input file parsing (txt, csv, jsonl, json, gz)
agent/profile.ts   per-company research (gather, then assemble), refresh diff, summary
agent/extract.ts   registry response → claims and evidence
agent/brreg.ts     HTTP client for the registers and NAV: concurrency, retries, budget, snapshots
agent/jobs.ts      NAV job feed index by employer organisation number
agent/website.ts   official website candidates, identity verification, profiles and contact links
agent/web.ts       safe fetcher for company websites: public-URL guard, robots.txt, limits
agent/types.ts     envelope schema
agent/test/        offline self-test and registry fixtures (fictitious companies)
scripts/           sample-batch.ts: random sample of real organisation numbers for smoke tests
server.ts, src/    web app
```
