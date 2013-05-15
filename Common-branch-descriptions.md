### master
As fixes and improvements for the next release are produced and considered stable they are merged into master.  Master is designed to be as stable as possible, and as close to release as possible.  But obviously is not as battle tested as the actual release artifacts.

### unstable_staging
Because releases leap frog, odd numbers being more risk than even numbers.  After an odd number release, any new features or risky changes will be merged into unstable_staging which will eventually become the next odd number release.  At the points where the next release will be an odd number, this branch has no function as all new development for the release will be done in master.

### gh-pages
Contains no code, and will never have master merged into it.  This contains the documents for the current website.