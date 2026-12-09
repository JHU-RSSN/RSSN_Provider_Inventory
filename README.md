# RSSN Provider Inventory

The GitHub Pages site for the Research Software Support Network (RSSN) service provider inventory. The provider inventory lists Johns Hopkins teams that support research software, data, and computing, with search, filters, and a profile page for each team.

**Live site:** https://jhu-rssn.github.io/RSSN_Provider_Inventory/

> The site follows the RSSN Service Provider Inventory questionnaire (Qualtrics, 2026 version). Listings are generated from the questionnaire's exports by `scripts/import_responses.py`.

## How it works

The site is built with [Jekyll](https://jekyllrb.com/), which GitHub Pages runs automatically. There's no server or database. Every push to `main` rebuilds the site in a minute or two.

- Each team is one Markdown file in `_providers/`. Jekyll turns each file into a profile page at `/providers/<file-name>/`, plus a card and a table row on the home page.
- The home page's search, filters, sorting, and Cards/Table switch run in the browser (`assets/js/directory.js`) using data Jekyll writes into the page at build time.
- `_data/fields.yml` lists every listing field, grouped the way the questionnaire groups them. It drives the profile page, the search data, the filter panel, and the import script.
- Allowed values for every list field live in `_data/taxonomy.yml`. They mirror the RSSN Service Provider Questionnaire.

## The listing file format

Every listing file lists every answer choice from the questionnaire, so people editing on GitHub select and unselect answers instead of typing them from memory. Choices that weren't picked are commented out with `# `, and Jekyll ignores commented lines, so the site only sees the selected answers. Each question's comment says whether it's **CHOOSE ONE** or **CHOOSE ALL THAT APPLY**:

```yaml
# Q13. Available to. CHOOSE ONE.
availability: "Hopkins-wide"
# availability: "JHU only"

# Q14. Who can engage this team. CHOOSE ALL THAT APPLY.
eligible:
  - "JHHS faculty"
  # - "JHHS staff"
```

The four service grids (Q16–19) are one `services` map that works like the form's grid: every service is followed by `not offered`, `offered`, or `strength` (offered and an area of strength; no more than five). The site works out the services and areas of strength from it (`_includes/service-levels.html`).

```yaml
services:
  "AI-Assisted Coding":              offered
  "Python or R Package Development": strength
  "Data Pipeline Automation":        not offered
```

`scripts/listing_format.py` reads and writes this format, and every script below uses it.

## Importing questionnaire responses

`scripts/import_responses.py` turns the Qualtrics export of the questionnaire into listings, one file per response. Export as a CSV, with "Use choice text" for values and the default header rows:

```sh
pip install pyyaml
python scripts/import_responses.py export.csv --dry-run   # report only
python scripts/import_responses.py export.csv
```

Answers are matched to the values in `_data/taxonomy.yml`. Anything that doesn't match, like an "Other" answer, is kept as text in that field's `_other` key. Columns are matched by question number (the Qualtrics export tag, such as `Q25`). A multi-select question's answers are split on commas. The service grids have one column per service, headed by the service's name; "Area of Strength" on its own counts as offered and a strength. For each file, the script lists what to check: answers that aren't listed choices, more than five areas of strength, or "None of the above" chosen alongside other compliance answers. Review each new file before committing, especially `school` and `unit`, since the form collects those as one free-text answer.

**Qualtrics is the source of truth.** Teams request changes, RSSN makes them in Qualtrics, and the script updates the listing to match the form. A listing edited by hand on GitHub is overwritten the next time that team's response is imported.

The script finds a response's listing by team name (Q10) and primary contact email (Q5). If both match one listing, that listing is updated. If neither matches, a new listing is created. If only one matches, the team may have been renamed or have a new contact, so the script writes nothing for that response and reports it as ambiguous for a person to check. Response IDs aren't used for matching, since a changed response often gets a new ID.

To import one listing, add `--only <file-name-or-response-id>`. The publish action in the private responses repo does this for each approved response.

If the report says "no column found for: …" or "no service-grid column found for: …", some questions weren't recognized in the export, and those answers won't update. Check the export's column headers before publishing.

If the questionnaire adds or renames an answer choice, add it to `_data/taxonomy.yml` first so it imports as a filterable value instead of a write-in.

## Adding or changing a listing

Listings come from the questionnaire in Qualtrics, not from edits on GitHub.

**New listings.** Teams complete the RSSN Service Provider Inventory Questionnaire (https://jh.qualtrics.com/jfe/form/SV_25j88N5th82nDsq), which the site's [Add your service](https://jhu-rssn.github.io/RSSN_Provider_Inventory/add-your-service/) page links to. RSSN sends the team's approver their response, and once the approver replies, publishes it with the **Publish or update listing** action in the private `RSSN_Responses` repo. The action opens a pull request here that adds the team's listing file. Merging it puts the listing live.

**Changes to a live listing.** Teams request changes by email (see below). RSSN makes the change in Qualtrics and publishes it the same way. Changes don't go back for approval.

**Editing a listing file by hand.** Every publish takes all of a team's answers from Qualtrics, so a hand edit lasts only until that team's next publish. Make any hand edit in Qualtrics as well.

The one routine hand edit is for a request that changes the team name (`title`) or the primary contact email (`contact.email`). The importer finds a team's listing by those two values, so change them in the listing file first, then make the change in Qualtrics and publish as usual. Otherwise the publish finds nothing to update (one changed) or creates a duplicate listing (both changed). The full steps are in section 5a of RSSN's approval playbook.

1. Open the team's file in `_providers/` and click **Edit this file**.
2. Change only the lines the request changes, with the new value exactly as it is in Qualtrics, and set `updated` to today's date. Don't rename the file: its name is the listing's web address.
3. Commit to a new branch and open a pull request. Check that **Files changed** shows only those lines, then merge it.

### Change requests by email (no GitHub needed)

Every profile has a **See all answers & request a change via email** button. It opens `/request-a-change/?team=<file-name>` (`request-a-change.html` and `assets/js/request-change.js`), which shows the team's whole listing as the questionnaire: every question, every answer choice, and the current answers selected. The visitor changes what's out of date and clicks **Prepare my email**; the page writes a plain-text summary (for example "Q25. Languages and development technologies: Add: Java / Remove: PHP", or "Databases: Not offered -> Offered") and opens it in their email program, with a Copy button as a fallback. Nothing is saved or sent by the site, so there's nothing to maintain beyond the page itself. The questions and choices come from `_data/fields.yml` and `_data/taxonomy.yml`, so the page stays in step with the listing files.

Emails go to `change_requests_email` in `_config.yml`. RSSN staff make the requested changes in Qualtrics, then export and import the response as usual.

### Reviewing a pull request

`python scripts/check_listings.py` checks every listing (or just the files you name) for the mistakes that are easy to make when editing: two answers left selected on a CHOOSE ONE question, an answer whose spelling no longer matches a choice (it would drop out of filters), a service marked with some other word, more than five strengths, or a line whose spacing broke the file. It reports line numbers and suggests the closest listed choice. It needs Python with PyYAML; if you'd rather not run it, check the same things by eye in the pull request's diff.

### Listing fields

Every field maps to a questionnaire question. The full list, with labels and question numbers, is in `_data/fields.yml`.

| Questionnaire section (2026) | Fields |
| --- | --- |
| Provider information (Q2–11) | `contact.name`, `contact.email` (Q4–5), `institution`, `school`, `unit`, `title`, `website`. Q2–3 (who filled out the form) and Q6–7 (the approver) are never published |
| Who you support (Q12–14) | `team_type`, `availability`, `availability_details` (Q20), `eligible` |
| Services & expertise (Q16–23) | `services` (Q16–19: every service as not offered / offered / strength), `services_other` (Q21), `examples` (Q22) |
| Optional paragraph (Q23) | the body text below the front matter |
| Technical capabilities (Q24–28) | `hands_on`, `languages`, `databases`, `devops`, `hosting` |
| Research experience (Q29–33) | `research_areas`, `stages`, `grant_estimates`, `pre_award`, `consult_scope` |
| Data, security & compliance (Q34–36) | `data_types`, `compliance`, `security_approach` |
| Engagement model (Q37–41) | `engagement_types`, `project_sizes`, `durations`, `takeover`, `collaborate` |
| Cost & funding (Q42–46) | `cost`, `free_limit`, `charges`, `minimum`, `funding` |
| Availability & support (Q47–50) | `accepting`, `lead_time`, `production_support`, `support_coverage` |
| Open source & sustainability (Q51–53) | `open_source`, `handoff_docs`, `maintenance` |
| Additional information (Q54) | `notes` |

Any list or single-answer field can also have a `<field>_other` text value for write-in answers. Listings also carry `updated` (the date of the response or last review) and `form_response_id` (the Qualtrics response the listing was last published from; it isn't used for matching).

**Privacy.** Only answers respondents agreed to publish go into listings, since this repository and site are public. The name and email of the person who filled out the questionnaire (Q2–3) and of the team lead who approves the listing (Q6–7) stay in the Qualtrics export. The import script never reads those columns, so they can't reach a listing file or the import report. `scripts/check_listings.py` flags a listing that has a `submitted_by` or `approved_by` field, and the publish action's privacy check stops if a respondent or approver name or email appears in its changes. The primary contact (Q4–5) is published, as the form says.

### The summary

Each card and profile opens with a summary built from the answers, as Q23 promises respondents: unit and team name, team type, availability, areas of strength, cost, lead time, and whether the team is accepting new work. The wording comes from the `phrase` values in `_data/taxonomy.yml`, and the template is `_includes/summary.html`. Cards use a shorter version (team type and cost), since they already show the rest.

### Pausing new requests

`accepting` (Q47) is its own field, so a team can pause or resume new requests without changing anything else. When it's `"Not at this time"`, the card and table show that under "Taking new work," and the profile gets a banner. A team asks for this like any other change: RSSN changes Q47 in Qualtrics and publishes it. (An edit to the listing file alone would be undone at the team's next publish.)

## Adding a filter or field

1. Add the field to `_data/fields.yml` in the right section, and its allowed values to `_data/taxonomy.yml`. The profile page picks it up automatically.
2. Run `python scripts/refresh_listings.py` to add it (and any new answer choices) to every listing file. Review the diff before committing. If you renamed a choice, update the listings that use the old wording first; the refresh keeps it and marks it "not one of the listed choices".
3. To filter on it, add it to the `filters` list at the bottom of `_data/fields.yml`.

## Teams that only serve their own unit

Some teams are listed so RSSN knows the capability exists, even though they don't take outside requests. Availability answers marked `internal: true` in `_data/taxonomy.yml` ("No - our services are limited to our own department/unit") flag these teams. On cards and in the table their "Available to" value is shown in plum with a lock, and their profiles open with a "Not taking outside requests" banner.

On the home page they're hidden by default behind a pre-checked "Only show teams that take requests from outside their unit" box at the top of the filters. The result count says how many are hidden, with a link to show them. "Clear all" doesn't change this box.

## Cards and table views

The home page shows cards by default. The Table button switches to a table with one row per team: name and school, top three areas of strength, available to, lead time, and taking new work. Each row's arrow opens a details row (the team's description, all strengths, languages, and data types); "Expand all" opens every visible row. Table rows come from `_includes/table-row.html`, cards from `_includes/card.html`, and both use `_includes/availability.html` and `_includes/accepting.html` for those values.

- **Filters, search, view, and sort all live in the page address** (`?view=table&sort=lead_time&dir=desc`), so they survive switching views, refreshing, and sharing a link.
- **Sorting** works from the Sort menu above either view or from the table's column headers (click again to reverse). Team and School sort A–Z. Available to, Lead time, and Taking new work sort in the order their answers are listed in `_data/taxonomy.yml`, so reordering a list there changes the sort. "Varies based on project" and "It's complicated" sort after the real answers, and blank answers ("Not reported") sort last, in either direction. Ties sort by team name.
- **Default order** lists listings A–Z.
- **Phones** (720px wide or less) show cards only; the Table button is hidden there.
- **Teams that don't do hands-on technical work** (Q24 = "No") show N/A for languages in the table and for the whole Technical capabilities section on their profile, instead of leaving those questions blank.

## Design

Colors follow the [Johns Hopkins color guidelines](https://brand.jhu.edu/visual-identity/colors/). Heritage Blue is used throughout, including the card accent. Every school and division shares it, so color carries no meaning. Type uses Source Serif 4 and Work Sans, two of the university's [open-source typefaces](https://brand.jhu.edu/visual-identity/typography/), with Georgia and Tahoma as fallbacks. All styles are in `assets/css/site.css`.

## Previewing locally (optional)

You only need this to preview changes before pushing. With Ruby installed:

```sh
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000/RSSN_Provider_Inventory/.

## Moving the repository

If the repo is renamed or transferred (for example to an RSSN organization), update `repository`, `url`, and `baseurl` in `_config.yml`, then turn on Pages again under **Settings → Pages**.
