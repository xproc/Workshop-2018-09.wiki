# XProc Workshop, 5-6 September 2018, Leipzig

## Adminstrivia

* Scribe: Norm
* Break for lunch at 13:00, recess for the day at 18:00

Norm: Achim suggested we should try to have a 1.0 spec ready for “last
call” by February. I think that’s a good plan. I everyone else thinks
that’s a good plan, I think the most important thing we can do at this
meeting is resolve the open issues.

General agreement.

Achim proposes that we discuss the static vs dynamic options and
variables first.

## Static and dynamic options and variables

Related issues [#473](https://github.com/xproc/3.0-specification/issues/473)
and [#506](https://github.com/xproc/3.0-specification/issues/506)

Achim begins with a little overview of static options and variables.

Erik observes that the current draft excludes import and
import-functions from the prologue. It probably doesn’t have to.

(Coffee is finally ready, Geert breaks out the Belgian chocolates, the
meeting stumbles to a temporary halt.)

Consequences of the current discussion:

* No static variables outside the prologue
* No shadowing of static variables or options (See
  [#506](https://github.com/xproc/3.0-specification/issues/506) which
  is greatly simplified by this resolution.)

Below, the group goes through the issues; we’re skipping the
step-related issues and the scribe isn’t attempting to capture
discussion on every issue that we decided not to discuss.

## [#29](https://github.com/xproc/3.0-specification/issues/29) Standardize cx:message attribute

Discussion becomes more broad; are `p:timeout` and `p:message` actually
options, or are they “just attributes” that are magic.

Consensus seems to be drifting towards making them options.

Lots of observations about the fact that time isn’t really something
XProc is concerned with. But this is just a question of pragmatism.

Implementation of timeout should be an optional feature.

Some discussion of `p:depends` which cannot be an AVT or an option
because it effects the graph during construction.

Martin proposes a step for this purpose. One that reports the time taken.

Proposal: In 3.0, `p:timeout` is just an attribute and must be constant.

General agreement.

Further discussion of the compound step solution.

Proposal: In 3.0, `p:message` will be an “ordinary option”; it can be
set with an AVT or via a `p:with-option`.

This introduces `p:with-option` on compound steps.

## [#142](https://github.com/xproc/3.0-specification/issues/142) Add severity to c:error attributes

Related to [#397](https://github.com/xproc/3.0-specification/issues/397),
Proposal for a unified validation reporting language.

Erik volunteers to investigate. David observes that it would be good to
have a group of validation experts describe a reporting language; it should
consider SVRL.

## [#267](https://github.com/xproc/3.0-specification/issues/267) Add a standard serialization method for binary

The answer for JSON is “json”. For binary, don’t specify a method, it’s
determined by the content type.

Consensus reached and added as a comment to the issue: In the absence
of a serialization method, the content-type should be considered. For
application/octet-stream, the content should be written out without
change. For other content-types, the results are
implementation-defined.

