## Donations and Funding
Thank you for your interest in donating to JELOS!  At this time we are not accepting financial contributions.  If you would like to volunteer or contribute in some way to our project, please read our [Code of Conduct](https://github.com/JustEnoughLinuxOS/distribution/blob/main/CODE_OF_CONDUCT.md#contributor-covenant-code-of-conduct) and [Contributing to JELOS](https://github.com/JustEnoughLinuxOS/distribution/blob/main/CONTRIBUTING.md#contributing-to-jelos) guides.  You are also encouraged to join us on Discord.  Our Discord invitation can be found at the top of our [WIKI home page](https://github.com/JustEnoughLinuxOS/distribution/wiki).

## Why Don't You Accept Donations?
* As an Open Source project our operational expenses are fairly low, so to us a donation of your time is much more valuable.
* Open Source development is not considered charitable activity in some parts of the world, including the United States.  Accepting donations can create unnecessary complexity for the project, and for the person donating.

## Current Operational Expenses
At JELOS we have been able to keep our expenses low by repurposing hardware and utilizing free services like GitHub to host our Open Source project and releases.  A summary of expenses is below:
| Item | Name | Qty | Cost | Period |
|----|----|----|----|----|
| Domain | jelos.org | 1| $12 | Annually |
| Email | jelos.org | 1 | $11 | Annually |
| Build Nodes | Marvin & Slartibartfast| 2 | $700	| One Time|
| Development Nodes | Trillian | 1 | $0 | |
| Project Hosting | GitHub | 1 | $0 | |
				
## Build Infrastructure
RandomDent operates as the primary build node for self-hosted GitHub actions. This is the node we use to build and push development and stable releases to GitHub. Trillian is our primary development host.  Node specs can be found in the table below:

| Name | CPU | Cores/Threads | RAM | Disk | Usage |
|----|----|----|----|----|----|
| marvin | Celeron N5095 | 4c/4t | 16GB | 1530GB SSD | GitHub Runner |
| slartibartfast | Celeron N5095 | 4c/4t | 16GB | 1530GB SSD | GitHub Runner |
| trillian | i5-8250U | 4c/8t | 16GB | 500GB SSD | Local Development |

## Project and Web Hosting
GitHub serves our release packages, as well as our WIKI.  Our domain, https://www.jelos.org is hosted with GitHub pages and is a simple WIKI redirect.  Currently, JELOS does not take advantage of functionality that requires a paid GitHub plan.

| Project | URL | Comment |
|----|----|----|
| JELOS | https://github.com/JustEnoughLinuxOS/distribution | Project site, Stable Release Repository. |
| JELOS Dev | https://github.com/JustEnoughLinuxOS/distribution-dev | Development Release Repository |
| Documentation | https://github.com/JustEnoughLinuxOS/distribution/wiki | JELOS User Documentation | 