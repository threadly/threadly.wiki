Threadly's versions are a pretty simple model.  Artifacts with -SNAPSHOT are current development.  And while they should always be usable (at minimum all unit tests will be passing), they are more likely to contain bugs.

Starting with version 1.0.0, we switched to using "Semantic Versioning" (with some minor tweaks).  This makes it easy to know exactly what level of effort and risk is included in any version change.  The version numbers now represent the following:

Given a version number MAJOR.MINOR.PATCH, each number increment represents:
 * MAJOR - Increments when threadly makes incompatible API changes.  If a developer is dependent on those API's they must change their software.
 * MINOR - Increments when threadly adds functionality in a backwards-compatible manner.  These introduce a _little_ more risk sometimes, but should not require the developer to update anything.
 * PATCH - Increments when threadly makes backwards-compatible bug fixes.  These are typically very low risk changes, and should be encouraged to be adopted quickly.  If for some reason a bug fix was high risk, we would increment the "MINOR" version number.