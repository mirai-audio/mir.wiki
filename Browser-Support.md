_Last Updated: 02/25/2017_

This statement describes the current status of the support process from design
to deployment. Expect this statement will adjust over time with changes in 
technology and project goals.

> We strive to support<sup>[[1](#cite:1)]</sup> an ever-widening set of
> target<sup>[[2](#target)]</sup> platforms
> as is feasibly possible—with respect to available project goals.

While developers strive to produce bug-free code on _all_ platforms, if a
bug exist on a non-supported target<sup>[[2](#cite:2)]</sup>, developers will
attempt to address them on a case-by-case basis as determined by the developers
and project goals.

The goal is to support<sup>[[1](#cite:1)]</sup> the latest (and previous)
version of the following browsers on a rolling basis. Each time a new version
is released, the project begins supporting that version and stops supporting
the third most recent version.


# Target

Currently Supported Browsers.

* Google Chrome: _latest_ (56), latest-1
  * macOS
* Mozilla Firefox: _latest_ (51), latest-1
  * macOS

# Future Target

These are tentative.

These are targets that request additional resources in order to support.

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

All browsers must have cookies and JavaScript enabled, certain features may require `localStorage` and `geolocation` that must be allowed by the user to enable full-featured experiences.

# Footnotes

1. <cite id="cite:1">
   What <em>Support</em> means
   <ul>
     <li>Actively design for the target from concept, planning through to release.
     <li>Actively develop to optimize the experience for the targets.
     <li>Actively QA the functionality on the target
     <li>QA Process does not result in a "FAIL", out of 3 possible results:
     <li>PASS: Feature adequately implements the design spec.
     <li>MVP: Feature implements a core MVP experience.
     <li>FAIL: Feature is unusable.
     <li>QA FAIL states result in bug fixes
     <li>QA MVP state improvements will be remedied on a case-by-case basis.
   </ul>
   </cite>

2. <cite id="cite:3">
   Non-Supported Targets
   <em>If the target is not on this list, that does not mean that it does not work.</em>
   <ul>
     <li>If a certain functionality/design is required to be supported on a
       non-supported target, it will be done on a case-by-case basis
     <li>No guarantee of exact visual or performance characteristics, but strive to
       balance the best experience possible for the widest feasible set of targets
     <li>Strive to fully support all other browsers on a case-by-case basis
     <li>Strive to deliver a progressively more hi-fidelity experience based on platform
       abilities
   </ul>
   </cite>


# References

* Influenced by [Google statement on browser support](https://support.google.com/a/answer/33864).