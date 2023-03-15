## Definitions of Done

#### Task DoD

Our Task DoD is a list of conditions that must be met before a task can be marked 'Done'. Our Task DoD are:

* Unit and / or acceptance tests must be added with the code.
* Code must follow our coding standard (see "Conventions & Standards" section)
* Code must have no smells (e.g., no leftover comments or print statements).
* Docstrings must be added to all public methods and Javadoc can build without warning.
* Independently-written code must pass a code review.
* On the merge request page, make sure 'delete branch after merge' is checked unless you're merging the dev branch.


#### Story DoD

* Acceptance tests must pass before a story is marked as done.
* Before a story is marked 'Done' on scrum board it must have been pushed to our dev branch.
* dev branch must always be green (i.e. all tests pass, and the project can be built and run from dev at any time).
* UI aspects should also be included here to keep all interfaces consistent. We may refer to UI guidelines (as a separate document).


* A sufficient amount of testing needs to be completed (unit, acceptance, manual, integration,...)
* Before a story is marked 'Done' on our project management tool it must have been pushed to our dev branch.
* dev branch must always be green (i.e. all tests pass, and the project can be built and run from dev at any time).
* UI aspects should also be included here to keep all interfaces consistent. We may refer to UI guidelines (as a separate document).

#### Sprint DoD

As with the Task and Story DoDs, our Sprint DoD is a list of conditions which must be met before a sprint can be marked 'Done'. Our Sprint DoD are:

* The sprint must be [correctly tagged](https://scrumboard.csse.canterbury.ac.nz/student-guide/assessment-sprint-deliverables#sprint-deliverables).
* Final commit must be pushed and merged onto the main branch.
* Data migration has been carried out (if needed).
* The README and other documentation must be up to date.

#### Yellow card policy

###### Lateness

1. If a member is late by over 5 minutes to stand-ups or 10 minutes to other sessions without letting the team (and PO if necessary) know, they will have to bring snacks to the next session. This is the first strike.
2. After a second strike, another team member will be [randomly selected](https://wheelofnames.com/kcd-qpw) to talk to the problematic member and try to resolve the issue within the team.
3. If a team member continues with this behaviour (receiving three strikes), we will communicate with the scrum master to resolve the issue.

All strikes will be documented within our wiki in a **journal of warnings**.

Each strike expires after 3 consecutive formal sessions without receiving another strike.

#### Decision-making Policy

If the team faces a disagreement regarding the project:

1. Majority vote, on the case of a tie we go to the scrum master.

#### Manual Testing Policy

Must be added to the manual testing [excel sheet](https://ucliveac-my.sharepoint.com/:x:/g/personal/jjo134_uclive_ac_nz/EQEFp2ka7tlHlch9FgvWv7sBpmPqgupst31SeybKaxuXwQ?e=Ewk02D).

#### Conventions & Standards

Our coding standards are:

* For Java: https://google.github.io/styleguide/javaguide.html
* For HTML/CSS: https://google.github.io/styleguide/htmlcssguide.html

Each task should have its own branch associated with it.

Our branch naming format is:\
Branches should be named as `StoryNumber-TaskNumber-Feature`, eg: `U8-T2-add-navbar`. The story and task numbers come from the backlog.