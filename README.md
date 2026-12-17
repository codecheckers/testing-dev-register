# testing-dev-register

A testing and development version of the CODECHECK Register to explore machine-to-machine workflows and test apps or new features before they are applied to the main register at <https://codecheck.org.uk/register/>.

## Data for announcing certificates

`persons.csv`, `venues.csv`, `codecheckers.csv` and `institutional-codecheckers.csv` are small copies of the files of the same name in [codecheckers/register](https://github.com/codecheckers/register) and [codecheckers/codecheckers](https://github.com/codecheckers/codecheckers), including the `fediverse` and `hashtags` columns ([register#217](https://github.com/codecheckers/register/issues/217)).
Together with `docs/1970-001/index.json` and `docs/1970-001/cert_1.png` … `cert_5.png` they give the development deployment of `@chekhovbot announce` ([chekhov#23](https://github.com/codecheckers/chekhov/issues/23)) one certificate to compose a toot about, without reading production data.
All people, accounts and identifiers are fake: the accounts are on `example.invalid`, and one author has no ORCID and one no account, so that a preview lists who could not be mentioned.

## Person pages

`docs/persons/<ORCID>/register.json` has the shape of the file of the same name on the [register's person pages](https://codecheck.org.uk/register/persons/index.html), for the number of checks and works `@chekhovbot codecheckers suggest` shows:

- `0000-0000-0000-0003` (`a-r-codechecker`) has three checks, not in order of date, and is the author of one work checked later than any of them
- `0000-0000-0000-0004` (`a-python-codechecker`) is only an author, and the one work is listed twice
- `0000-0000-0000-0005` (`a-geospatial-codechecker`) has one check and no work
- everybody else in `codecheckers.csv` has no page, as somebody who is not on the register yet

## Organisations of a venue

The `organisations` column of `venues.csv` lists where a venue's checked repositories may be, besides `codecheckers` on GitHub and `cdchck` on GitLab, for rule `CC-REG-009` ([chekhov#76](https://github.com/codecheckers/chekhov/issues/76)):

- `FAKE Conference 2024` has two GitHub organisations; `reproducible-agile` is real, so that a check can read a published `codecheck.yml` there
- `FAKE University Lab` has one on GitHub and a subgroup on GitLab
- `FAKE MIT Testing Dept` has an invalid entry, without a platform, next to a valid one
- the other venues have none
