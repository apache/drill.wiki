The code for the mechanisms described here is complete and unit tested except for JSON issues described later. Some of the code is merged into Apache master, other code remains in a private branch pending review. Knowing the location of the code will allow you to follow along in the code as we discuss concepts.

## Code in Master

The following pull requests have already been merged into master.

[DRILL-5688](https://github.com/apache/drill/pull/887): Add repeated map support to column accessors 

[DRILL-5657](https://github.com/apache/drill/pull/914): Size-aware vector writer structure - Provides the basics of the "result set loader" layer, but excludes list, repeated list and union support.

## Active PRs

[DRILL-6049](https://github.com/apache/drill/pull/1085): Misc. hygiene and code cleanup changes - Includes all the non-core changes from the project to separate out non-core from core changes.

## Private Branch

The bulk of the mechanism described in these notes still reside in a [private branch](https://github.com/paul-rogers/drill/tree/RowSetRev3) in GitHub.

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