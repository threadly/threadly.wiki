### master
As fixes and improvements for the next release are produced and considered stable they are merged into master.  Master is designed to be as stable as possible, and as close to release as possible.  But obviously is not as battle tested as the actual release artifacts.

### unstable_staging
New features and changes need to go through unstable_staging first for the most part.  This gives Jenkins an ability to run unit tests and verify them before they get into master.  **Any pull requests should be attempting to go into unstable_staging.**  Once things are in unstable_staging, they may remain there for a while until they become more stable.  Or they may get immediately merged/cherry-picked into master.

### gh-pages
Contains no code, and will never have master merged into it.  This contains the documents for the current website.