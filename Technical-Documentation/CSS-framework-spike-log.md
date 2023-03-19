All spikes must be time-boxed, as it would give an indication of how hard it will be for the team to pick up on the new codebase or new technology. The overall process to run a spike is a follow:

Specify a question you want to answer
Specify its duration, typically it should last for a few hours at most (typically no more than 2 or 3 working sessions, see Logging). After each session, you have to ask yourself whether it is worth continuing (by yourself).
Write some example code, ideally in your own codebase (in a separate branch). The best outcome of a spike is a merge request.
Evaluate the pros and cons of using that particular solution, including a discussion on how long it took you and your pain points.
All of the above must be recorded in your wiki, even if the spike was unsuccessful. Spike results must be discussed within your team to agree on the next steps forward, i.e. accept the merge request and/or take on the new technology, or look for another solution (including, coming back to have a discussion with the PO or brainstorme the ideas on a drawing board).

Approval
This should include:
why you need it, including the story number
library version number
a list of the tangible benefits of using this library, in comparison to other alternatives
link to a research spike in your wiki
report and link from your search regarding potential security threats, using below tools:
nvd search
security snyk
security database
A list of the risks of using this library and how you will mitigate these risks (e.g., onboarding time, security, re-engineering).
Confirmation that the license for the external library allows for the commercialisation of the closed source (binary version) of the application you are creating. It is your responsibility to comply with any conditions of the license, for example, crediting the library in the readme file, or adding headers to source code files.
If the teaching staff allows for the library to be used, it is your responsibility to manage these risks appropriately. It is very unlikely that the PO will approve stories to mitigate unintended consequences of using any external libraries.

---

## Should we use a CSS framework to simplify, streamline, and improve both the implementation of styling and visual quality of our application? (3 hours)

### Proposed third party library/package: **[Bootstrap](https://getbootstrap.com/)**