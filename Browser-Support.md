_Last Updated: 02/25/2017_

> This statement describes the current status of the support process from design
> to deployment. Expect this statement will adjust over time with changes in 
> technology and project goals.

# Browser Support Statement

We strive to support<sup>[[1](#what-support-means)]</sup> an ever-widening set of
target<sup>[[2](#target)]</sup> platforms
as is feasibly possible—with respect to project goals.

While developers strive to produce bug-free code on _all_ platforms, if a
bug exist on a non-supported target<sup>[[2](#non-supported-targets)]</sup>,
developers will attempt to address them on a case-by-case basis as determined
by the developers and project goals.

The goal is to support<sup>[[1](#what-support-means)]</sup> the latest (and previous)
version of the following browsers on a rolling basis. Each time a new version
is released, the project begins supporting that version and stops supporting
the third most recent version.


# Target

Currently supported browsers.

* Google Chrome: _latest_ (56), latest-1
  * macOS
* Mozilla Firefox: _latest_ (51), latest-1
  * macOS

# Future Target

These are tentative.

These are targets that require additional resources in order to support.

* Google Chrome: _latest_ (56), latest-1
  * iOS: See above
  * Android: See above
  * Windows: See above
  * Linux: See above
* Firefox - _latest_ (51), latest-1
  * iOS: See above
  * Android: See above
  * Windows: See above
  * Linux: See above
* Safari - 10, 9
  * macOS: See above
  * iOS: See above
* Microsoft Edge - latest (38), latest-1
  * Windows 10

All browsers must have cookies and JavaScript enabled, certain features may require
`localStorage` and `geolocation` that must be allowed by the user to enable
full-featured experiences.

# Footnotes

## What <em>Support</em> means

* Actively design for the target from concept, planning through to release
* Actively develop to optimize the experience for the targets
* Actively QA the functionality on the target
* QA Process does not result in a "FAIL", out of 3 possible results
  * PASS: Feature adequately implements the design spec
  * MVP: Feature implements a core MVP experience
  * FAIL: Feature is unusable
    * QA FAIL states result in bug fixes
    * QA MVP state improvements will be remedied on a case-by-case basis.

## Non-Supported Targets

_If the target is not on this list, that does **not** mean that it does not work._
Non-supported means that we do not actively test against the platform.

* If a certain functionality/design is required to be supported on a
  non-supported target, it will be done on a case-by-case basis
* No guarantee of exact visual or performance characteristics, but strive to
  balance the best experience possible for the widest feasible set of targets
* Strive to fully support all other browsers on a case-by-case basis
* Strive to deliver a progressively more hi-fidelity experience based on platform
  abilities


# References

* Influenced by [Google statement on browser support](https://support.google.com/a/answer/33864).