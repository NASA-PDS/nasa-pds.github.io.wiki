# Issue Tracking



## Getting Started with Zenhub

Go to the applicable board to view / create / update new tickets:

* [PDS EN Github (public) Development](https://app.zenhub.com/workspaces/pdsen-workspace-5c87e859b7a0872dd10b87c5/board?repos=186914179,225741245,247182582,179379537,192617533,211189958,245216997,236086558,236099103,253108483,200280392,251664703,170207812,193572640,198717028,193800615,225956031,84491609,199739690,198517222,193560281)

* [PDS EN JPL Internal Development](https://zenhub.jpl.nasa.gov/app/workspaces/pdsen-dev-internal-5d5ff11ab8761871eb7ed692/board?repos=27663,28856,29312,28901,25759,24033,23921,28407,23450,23220,23446,28406,23894,28296)

* [PDS EN JPL Internal Operations](https://zenhub.jpl.nasa.gov/app/workspaces/pds-ops-5e444561fe7e060b0e514b07/board?repos=31090,31009,31007)

Alternatively, you can install the Zenhub Chrome/Firefox extension to
view Zenhub within Github:

* [Zenhub for Github.com](https://www.zenhub.com/extension)
* [Zenhub for JPL Github Enterprise](https://zenhub.jpl.nasa.gov/)

## Issue Creation Best Practices

The PDS has uses the article [“Naming Guide For Task, Bug, and User Story Titles”](https://stratejos.ai/blog/naming-task-bug-user-story-titles/) for issue best practices.

*Here are some high-priority best practices we really want to try to follow:*

-  In general, for tasks, bugs, and new features, at minimum, **start
   the title with a verb** (e.g. Ingest some data from somewhere or
   Update this page with some change)
-  **Title** should be able to tell someone what was fixed or completed

   -  We plan on using these issue titles for generating changelogs and
      report automatically

-  Use [autolinked references](https://help.github.com/en/enterprise/2.18/user/github/writing-on-github/autolinked-references-and-urls#issues-and-pull-requests) wherever possible for traceability

   -  Using references is a *HUGE* benefit in streamlining productivity,
      project management, provenance, and requirements/test
      traceability.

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



## Help with Zenhub

We use Zenhub to visualize all our tickets across Github.com
repositories.

-  [How to use Zenhub](https://help.zenhub.com/support/solutions/articles/43000010778-what-is-zenhub-an-intro-to-zenhub-in-github)
-  [Zenhub Support](https://help.zenhub.com/support/home>)

References
----------

-  https://gist.github.com/robertpainsi/b632364184e70900af4ab688decf6f53
-  https://help.github.com/en/enterprise/2.18/user/github/writing-on-github/autolinked-references-and-urls#issues-and-pull-requests
