Git give us wide flexibility in how we use version control to share and manage code. Our team found a balance between this flexibility and the need to collaborate and share code in a consistent manner. We Adopt a branching strategy for our team so that we could collaborate better and spend less time managing version control and more time developing code.
 
##Main branches
The central repo holds two main branches with an infinite lifetime:
* master
* develop
 
 
The master branch at origin should be familiar to every Git user. Parallel to the master branch, another branch exists called develop.

We consider origin/master to be the main branch where the source code of HEAD always reflects a production-ready state.

We consider origin/develop to be the main branch where the source code of HEAD always reflects a state with the latest delivered development changes for the next release. This is where any automatic nightly builds are built from.

When the source code in the develop branch reaches a stable point and is ready to be released, all of the changes should be merged back into master somehow and then tagged with a release number. How this is done in detail will be discussed further on as part of or CI/CD process.
Therefore, each time when changes are merged back into master, this is a new production release by definition.
 
## Supporting branches
Next to the main branches master and develop, our development model uses a variety of supporting branches to aid parallel development between team members, easy tracking of features, prepare for production releases and to assist in quickly fixing live production problems.
The different types of branches we use are:
* Feature branches
* release
* hotfix

Each of these branches have a specific purpose and are bound to strict rules as to which branches may be their originating branch and which branches must be their merge targets. The branch types are categorized by how we use them. They are of course plain old Git branches.

### Feature branches

> May branch off from:
* develop

> Must merge back into:
* develop

> Branch naming convention: FT_ or anything except master, develop, release, or hotfix

Feature branches are used to develop new features for the upcoming or a distant future release. When starting development of a feature, the target release in which this feature will be incorporated may well be unknown at that point. The essence of a feature branch is that it exists as long as the feature is in development, but will eventually be merged back into develop (to definitely add the new feature to the upcoming release) or discarded (in case of a disappointing experiment).

### Release branches

> release is a protected branch
> May branch off from:
* develop: for initial creation then from
* release: for subsequent release bug fixes

> Must merge back into:
* develop and master

> Branch naming convention: RC_<JIRA Ticket Number>

Release branches support preparation of a new production release. They allow for last-minute dotting of i’s and crossing t’s. Furthermore, they allow for minor bug fixes and preparing meta-data for a release (version number, build dates, etc.). By doing all of this work on a release branch, the develop branch is cleared to receive features for the next big release.

### Hotfix branches
> hotfix is a protected branch
Hotfix Branches

> May branch off from:
* master: for initial creation then from
* hotfix: for subsequent hotfix bug fixes

> Must merge back into:
* develop and master

> Branch naming convention: HF_<JIRA ticket number>

Hotfix branches are very much like release branches in that they are also meant to prepare for a new production release, albeit unplanned. They arise from the necessity to act immediately upon an undesired state of a live production version. When a critical bug in a production version must be resolved immediately, a hotfix branch may be branched off from the corresponding tag on the master branch that marks the production version.

The essence is that work of team members (on the develop branch) can continue, while another person is preparing a quick production fix.
 