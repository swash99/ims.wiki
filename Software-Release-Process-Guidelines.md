### Development Life Cycle Goal
We want to aim for frequent, faster and smaller release cycles in our development process. This will help:
- keep released versions focused on a set of well-defined issues
- keep the software churn more manageable when merging/rebasing back into master
- catch and address bugs and minor improvements quickly with frequent development iterations
- minimize the delivery time for product improvements to the end user

### Versioning Convention
The convention being used to define version number for software milestones/releases:

_**[major].[minor].[maintenance]**_

The different version components are incremented when:

**[major]:** new features visible to the end user are added.

**[minor]:** enhancements/improvements are made to existing features.

**[maintenance]:** bugs fixes or internal refactoring -- not visible to end user.


When a more significant version number component is incremented, it resets the less significant components to 0. Examples:

| Old Version  | New Version  | 
| ------------- | ------------- |
| 1.0.4 | 1.0.5 | 
| 1.1.7 | 1.2.0 | 
| 1.1.8 | 2.0.0 |


The more significant version number component can be an umbrella for less significant changes. Example:


| Version Change  | New Features  | Existing Feature Improvements | Bug Fixes | Internal Refactoring |
| -------------   | ------------- | --------- | --------------- | -----------|
| 1.0.4 -> 1.0.5  | :x: | :x: | :white_check_mark: | :white_check_mark: |
| 1.1.7 -> 1.2.0  | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| 1.1.8 -> 2.0.0  | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |

### Branches
A new git branch should be created for each version release. All commits related to issues scheduled for that release will be made in the branch at the end of which the branch will be rebased to master and deleted. 

### Tags
On completion and rebase of a release branch, master branch should be marked by an [annotated tag](https://git-scm.com/book/en/v2/Git-Basics-Tagging) in the git repository. The tag should be named after the release version (e.g. v2.0.1) and its details should contain a small summary of the major changes included in the release.
