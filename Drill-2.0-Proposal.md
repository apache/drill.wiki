# Drill 2.0 Proposal

This page serves to document a proposal for Drill 2.0.  At the time of writing, we are currently gearing up to release Drill 1.20.0 which means that we have released 19 versions of Drill since it was deemed stable enough to warrant a 1.0 label.  Since the second phase of this project's life began there have been some things which have been discussed which are breaking changes.  This page serves to document proposed breaking changes that could be included in a Drill 2.0.  Please feel free to add your ideas in the knowledge that a subset will be ultimately be selected by the dev team as the basis for a 2.0 release.

### Query planner

* Rebase on current Calcite and review our customisations.

### Packaging and distribution

* Split Drill installation packages into "core" and "extra".
* Install plugins and UDFs from an online marketplace, _a la_ the Eclipse marketplace.

### APIs and connectors