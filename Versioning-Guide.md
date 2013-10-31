Threadly's versions are a pretty simple model.  Artifacts with -SNAPSHOT are current development.  And while they should always be usable (at minimum all unit tests will be passing), they are more likely to contain bugs.

There used to be a difference between odd and even version numbers for releases.  This is no longer true.  All releases attempt to have the same level of stability, but obviously some releases may have more or less risky changes than others.

Once we release version 1.0.0 our version scheme will change.  We will start using "Semantic Versioning" which will be represented as the following:

Given a version number MAJOR.MINOR.PATCH, increment the:
    MAJOR version when you make incompatible API changes,
    MINOR version when you add functionality in a backwards-compatible manner, and
    PATCH version when you make backwards-compatible bug fixes.