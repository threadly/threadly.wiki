Threadly's versions are a pretty simple model.  Artifacts with -SNAPSHOT are current development.  And while they should always be usable (at minimum all unit tests will be passing), they are more likely to contain bugs.

Starting with version 5.0, we switched to using a two digit versioning.  This takes the "Semantic Versioning" (described below since 1.0.0), but combines the PATCH and MINOR version into the last number.  The reason for this change is that in the years we have found no stability or other behavior characteristics which needs to be described by this last digit.  In addition we often times would find ourselves waiting on releasing minor changes because we don't want to increment that middle digit.  In summary, there was no reason to communicate out a difference between a MINOR and PATCH release.

Starting with version 1.0.0, we switched to using "Semantic Versioning" (with some minor tweaks).  This makes it easy to know exactly what level of effort and risk is included in any version change.  The version numbers now represent the following:

Given a version number MAJOR.MINOR.PATCH, each number increment represents:
 * MAJOR - Increments when threadly makes incompatible public API changes.  If a developer is dependent on those API's they must change their software.

 * MINOR - Increments when threadly adds functionality in a backwards-compatible manner.  These introduce a _little_ more risk sometimes, but should not require the developer to update anything.

 * PATCH - Increments when threadly makes backwards-compatible bug fixes.  These are typically very low risk changes, and should be encouraged to be adopted quickly.  If for some reason a bug fix was high risk, we would increment the "MINOR" version number.

** NOTE about API backwards compatibility:

Only public API's are considered when being backwards compatible, if you are extending threadly classes you may find more difficulties in upgrading.  In addition interfaces may be expanded at any time (but only reduced in MAJOR api version changes).  So if you are implementing your own versions of threadly interfaces, you may find the need to expand functionality as you update.  For these reasons, if you find yourself needing to either extend our classes to get access to protected functionality, or making your own implementation of interfaces...It's always worth trying to provide us a pull request if you find something you want to extend within threadly.  That way we will take on the burden of maintaining compatibility with your needs.