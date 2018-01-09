The code for the mechanisms described here is complete and unit tested except for JSON issues described later. Some of the code is merged into Apache master, other code remains in a private branch pending review. Knowing the location of the code will allow you to follow along in the code as we discuss concepts.

The code itself has many comments and explanations; it is the best resource to understand the detailed algorithms and approaches.

## Code in Master

The following pull requests have already been merged into master.

[DRILL-5688](https://github.com/apache/drill/pull/887): Add repeated map support to column accessors 

[DRILL-5657](https://github.com/apache/drill/pull/914): Size-aware vector writer structure - Provides the basics of the "result set loader" layer, but excludes list, repeated list and union support.

## Active PRs

[DRILL-6049](https://github.com/apache/drill/pull/1085): Misc. hygiene and code cleanup changes - Includes all the non-core changes from the project to separate out non-core from core changes.

## Private Branch

The bulk of the mechanism described in these notes still reside in a [private branch](https://github.com/paul-rogers/drill/tree/RowSetRev3) in GitHub.

Commit 7b36208f0d1040a994da9214f3ed2c4ae5e0c748 is a roll up of most of the work done over the last five months since DRILL-
5657 was issued.

Commits from 18ad03577811b748c253001ff3e2bea18b440542 on are new work done to add repeated list support for the JSON reader in the new mechanism.

Commits between these two represent the work to factor out non-core code into the DRILL-6049 PR.

## Pull Request Plan

The work is large. Experience shows that PRs work best when they are compact. (DRILL-5657, for example, took about five months to review -- far too long because he PR was far too large.) To better match the Drill PR process, the following is one possible PR plan, moving from the bottom up:

* Vector classes
* Vector accessors, especially the revision of the reader level. This can be split into pieces if needed.
* Accessors for list, repeated list and union vectors
* Revision to the Result Set Loader layer (bug fixes, incorporating the above)
* Operator framework
* Scan operator
* Scan framework (incorporates the projection revisions)
* CSV and Mock data source revisions
* JSON reader revision (assumes resolution of the design issues in [DRILL-6035](https://issues.apache.org/jira/browse/DRILL-6035).

The code is integrated: each layer depends on the one below (though there are no upward dependencies). So, some temporary development may be required to break the dependencies to allow the above split.

Experience suggests that the best way to proceed is on each commit is to:

* Identify a set of files for a new PR.
* Create a new branch for that commit off of master.
* Use `get checkout` to grab each file one-by-one from `RowSetRev3`.
* Build.
* Fix issues, such as missing dependencies.
* Run pre-commit tests.
* Issue the PR.
