- [User Story Development](#user-story-development)
  * [What is a user story?](#what-is-a-user-story-)
  * [User Story Template](#user-story-template)
  * [User Story Examples](#user-story-examples)
  * [Acceptance Criteria](#acceptance-criteria)
  * [Acceptance Criteria Template](#acceptance-criteria-template)
- [Issue Creation Best Practices](#issue-creation-best-practices)
- [Pull Request Titles](#pull-request-titles)
- [Bug Prioritization Policy](#bug-prioritization-policy)
- [Tracking Issue Backlog with Zenhub](#tracking-issue-backlog-with-zenhub)
  * [Product Backlogs](#product-backlogs)
  * [Release Backlog](#release-backlog)
  * [Sprint Backlog](#sprint-backlog)
  * [Help with Zenhub](#help-with-zenhub)
- [References](#references)

## User Story Development

The Agile equivalent for requirements, user stories are intended as a more user-friendly, user-focused method for describing the what, why, how, and who for system features and expected functionality.

### What is a user story?

A concise, written description, of a piece of functionality that will be valuable to a user (or owner) of the software.

A **good user story**  is:
* **I**ndependent
* **N**egotiable
* **V**aluable to users or customers
* **E**stimatable
* **S**mall
* **T**estable

### User Story Template
**As a <user role>, I can <goal> so that <motivation>**

* Role - the user role for the story. e.g. user, developer, node operator, systems administrator
* Goal - what the user is trying to accomplish
* Motivation - why the user wants to accomplish it

### User Story Examples
* As a user, I can backup my entire hard drive. (Epic)
* As a power user, I can specify files or folders to backup based on file size, date created and date modified.
* As a user, I can indicate folders not to backup so that my backup drive isn't filled up with things I don't need saved.

### Acceptance Criteria

* Provide the criteria to determine if the story has been correctly and fully implemented.
* Developed before stories are implemented to provide guidance to developers

Why the user wants to accomplish it

For example: `As a user, I want to be able to view my Order History **so that I can check on the status of previous purchases.`

### Acceptance Criteria Template

**Given <a condition>**
**When I perform <an action>**
**Then I expect <the result>**

For example:
```
Given that I have previously created an account
When I attempt to create an account
Then I expect to receive a notification that I already have an account
Then I expect to be forwarded to a login screen
```

### What Make Good Acceptance Criteria?
* States intent “what” not solution “how”
   * ✅ The customer can choose the shipping method
   * ❌ The customer can select the shipping method from a drop‐down
* Independent of implementation
* Clear unambiguous language
* Rather high level (not every detail is documented)

---

## Issue Creation Best Practices

The PDS has used the article [“Naming Guide For Task, Bug, and User Story Titles”](https://stratejos.ai/blog/naming-task-bug-user-story-titles/) for enhancement and bug issue creation best practices.

*Here are some high-priority best practices we really want to try to follow:*

-  In general, for enhancements and bugs, at minimum, **start
   the title with a verb** (e.g. Ingest some data from somewhere or
   Update this page with some change)
-  **Title** should be able to tell someone what was fixed or completed
   -  We plan on using these issue titles for generating changelogs and
      report automatically
-  Use [autolinked references](https://help.github.com/en/enterprise/2.18/user/github/writing-on-github/autolinked-references-and-urls#issues-and-pull-requests) wherever possible for traceability
   -  Using references is a *HUGE* benefit in streamlining productivity,
      project management, provenance, and requirements/test
      traceability.

---

## Pull Request Titles

We now use [GitHub automated release notes](https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes), which use PR titles to generate. Since our Release Notes are "user-focused", let's try our best to make these titles "user-friendly", for example:

* New utility to validate references using the registry
* Fixed bug with handle members of a collection (`/products/{lidvid}/members`)
* etc.

---

## Bug Prioritization Policy

PDS follows a bug/defect prioritization policy that is similar to that used by flight projects, with a twist for the needs of issue tracking.
|                |         |        |        | Consequence |          |          |
| :----:         | :----:  | :----: | :----: | :----:      | :----:   | :----:   |
|                |         | **1**  | **2**  | **3**       | **4**    | **5**    |
|                | **5**   | LOW    | MEDIUM | HIGH        | CRITICAL | CRITICAL |
|                | **4**   | LOW    | MEDIUM | HIGH        | HIGH     | CRITICAL |
| **Likelihood** | **3**   | LOW    | MEDIUM | MEDIUM      | HIGH     | HIGH     |
|                | **2**   | LOW    | LOW    | LOW         | MEDIUM   | MEDIUM   |
|                | **1**   | LOW    | LOW    | LOW         | LOW      | MEDIUM   |

| Level	| Description |	Consequence Definitions |
| ----------- | ----------- | ----------- |
| 5 |	Very High |	Mission Failure |
| 4 |	High |	Significant reduction in mission return |
| 3 |	Moderate |	Moderate reduction in mission return |
| 2 |	Low |	Small reduction in mission return |
| 1 |	Very low |	Minimal reduction in mission return |

| Level	| Description |	Level Definition |	Percentage (%) |
| ----------- | ----------- | ----------- | ----------- |
| 5 |	Very High |	Almost certain |	70% < X ≤ 100% |
| 4 |	High |	More likely than not |	50% < X ≤ 70% |
| 3 |	Moderate |	Significant likelihood |	10% < X ≤ 50% |
| 2 |	Low |	Unlikely |	1% < X ≤ 10% |
| 1 |	Very Low |	Very unlikely |	X ≤ 1% |

---

## Tracking Issue Backlog with Zenhub

We use Zenhub to visualize all our tickets across all our NASA-PDS Github repos. Because of the large number of projects and issues, the issues are organized into several different Kanban boards for hopefully more clear understanding of priority.

### Product Backlogs

The [product backlog](https://www.agilealliance.org/glossary/backlog/) is a list of the new features, changes to existing features, bug fixes, infrastructure changes or other activities that a team may deliver in order to achieve a specific outcome.

These backlogs should be organized and prioritized so the team knows what should be considered heading into the next release planning effort.

Here are the product backlog boards for the currently active PDS projects:

| Product / Project Name | Workspace        | Applicable Repos  |
| ---------------------- | ---------------- | ----------------- |
| **Registry Services** | [Product Backlog - Registry + API](https://github.com/NASA-PDS/pds-registry-app#workspaces/product-backlog---pds-registry-services-605e2c6078f0bb000e4a0257/board?repos=199739690,225741245,245216997,258831504,258831302,258831173,285893877,281708564,290334234,306135197,321776702,335064279,344649941,333155886,319689157,348105111) | pds-registry-app, archive-analytics, harvest, pds-registry-common, pds-registry-ingest, pds-registry-mgr-elastic, pds-registry-mgr-solr, registry-api-service, pds-api-service, pds-api-pythonlib, pds-api-javalib, pds-api-client, pds-api, api-search-query-lexer, pds-api-notebook, registry-ci, supplementer |
| **DOI Service** | [Product Backlog - DOI Service](https://app.zenhub.com/workspaces/product-backlog---doi-service-60543ff2501ec700108cd24b/board?repos=236099103,296461390) | pds-doi-service, pds-doi-ui |
| **PDS Web Modernization** | [Product Backlog - PDS UX](https://app.zenhub.com/workspaces/product-backlog---pds-ux-6036f24c667ba4001aba62d4/board?repos=267707436,267908922,282072737,282072810,190789452) | PDS.nasa.gov-UX, archive-viewer, pds-wds, pds-wds-react, pds-wds-web |
| **DevOps** | [Product Backlog - DevOps](https://github.com/nasa-pds/roundup-action#workspaces/product-backlog---devops-605f811bee6e6e000ee3aacf/board?repos=248794079,260237803,276547328,287305105,295559533,287459055,295561071) | roundup-action, gh-action-pds4-ldd, git-ping, github-actions-base, pds-github-util, pdsen-corral, pdsen-operations |
| **Data Stewardship** | [Product Backlog - Data Stewardship](https://github.com/nasa-pds/pds4-information-model#workspaces/product-backlog---data-stewardship-60d480fd145be20010ce3e1e/board?repos=193572640,198717028,193800615,84491609,193560281) | validate, pds4-jparser, pds4-information-model, pds3-product-tools, PLAID |
| **PDS Operations** | [PDS Operations](https://github.com/nasa-pds/pdsen-operations#workspaces/pds-operations-60d48688b222a9001159e4d0) | pdsen-operations |
| **Everything else** | [Product Backlog - The Rest](https://github.com/nasa-pds/pds4-information-model#workspaces/product-backlog---the-rest-605e720f59d3bd0014a8bbdb/board?repos=193572640,170207812,186914179,198717028,198517222,84491609,192617533,211189958,247182582,253108483,200280392,251664703,225956031,260237835,268620006,285112581,298349535,308453222,342324700,348036702)  (filter by individual repos) | everything else |
| **Portfolio Backlog (view only)** | [Portfolio Backlog (view only)](https://github.com/nasa-pds/nasa-pds.github.io#workspaces/portfolio-backlog-view-only-5c87e859b7a0872dd10b87c5/board?repos=193560281,193800615,193572640,170207812,186914179,198717028,198517222,84491609,192617533,199739690,211189958,225741245,236086558,236099103,245216997,247182582,253108483,200280392,251664703,225956031,256052135,258831504,258831302,258831173,248794079,260237835,267707436,267908922,268620006,272849847,260237803,276547328,285112581,282072737,285893877,281708564,282072810,290334234,298349535,287305105,295559533,287459055,296461390,295561071,306135197,308453222,190789452,321776702,335064279,342324700,344649941,333155886,319689157,348105111,348036702) (filter by individual repos) |  All |

### Release Backlog

The release backlog is the subset of themes and/or specific tasks from the product backlog(s) that a team targets to deliver during a release. These are decided upon during the release planning effort, and can be found in the `Release Backlog` swimlane of the Product Backlogs.

### Sprint Backlog

The [sprint backlog](https://www.agilealliance.org/glossary/sprint-backlog/) is the subset of product backlog that a team targets to deliver during a sprint in order to accomplish the sprint goal and make progress toward a desired outcome.

[Sprint Backlog Workspace](https://app.zenhub.com/workspaces/sprint-backlog-6053ba71f2436f000efb94ca/board?repos=193560281,193800615,193572640,170207812,186914179,198717028,198517222,84491609,192617533,199739690,211189958,225741245,236086558,236099103,245216997,247182582,253108483,200280392,251664703,225956031,256052135,258831504,258831302,258831173,248794079,260237835,267707436,267908922,268620006,272849847,260237803,276547328,148506948,285112581,282072737,285893877,281708564,282072810,290334234,298349535,287305105,295559533,287459055,296461390,127038887,127350619,295561071,306135197,308453222,190789452,321776702,335064279,342324700,344649941,333155886,319689157,348105111,348036702,346503175,349191592) : Team should use this board to provide status on current work and look for the next items to work on.


### Help with Zenhub

-  [How to use Zenhub](https://help.zenhub.com/support/solutions/articles/43000010778-what-is-zenhub-an-intro-to-zenhub-in-github)
-  [Zenhub Support](https://help.zenhub.com/support/home>)

---

## References

-  https://gist.github.com/robertpainsi/b632364184e70900af4ab688decf6f53
-  https://help.github.com/en/enterprise/2.18/user/github/writing-on-github/autolinked-references-and-urls#issues-and-pull-requests
