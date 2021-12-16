[//]: # (Comment: Every Question in this list has two spaces at the end THAT MUST NOT BE REMOVED!!)

## General

**Q.** Are you an open source lawyer / why should I trust that you know anything about this stuff?  
**A.** **I am not a lawyer, and neither I nor this tool provide legal advice!**  But I did work for an [open source software foundation](https://www.finos.org/) (now part of the Linux Foundation) for some years, and as part of that role worked closely with the Foundation's legal counsel (an open source specialist) on matters including open source licensing, and more peripherally with other software license legals folks, the SPDX group, Linux Foundation staff, etc.  As a result I have a perhaps-slightly-more-than-layman's understanding of this space, but more importantly a very great appreciation for how critically important due diligence is when using / incorporating 3rd party open source software.

**Q.** If this isn't legal advice, what is the point of tools-licenses?  
**A.** To help expedite the _inherently manual_ open source license due diligence you (should) perform on your projects.

**Q.** Why aren't the same total license counts reported by the `licenses` and `check-asf-policy` tasks?  
**A.** Because some dependencies have multiple licenses, and the `check-asf-policy` task only uses the least restrictive one to categorise that dependency.

## `licenses` task

[See the `lice-comb` project's FAQ](https://github.com/pmonks/lice-comb/wiki/FAQ).

**Q.** The license task says "Unable to determine licenses for these dependencies", gives me a list of deps and then asks me to raise an issue [here](https://github.com/pmonks/lice-comb/issues/new?assignees=pmonks&labels=unknown+licenses&template=Unknown_licenses_tools.md). Why?  
**A.** That message appears when there is no identifiable license information in the dependency's artifacts AND the dependency has no fallback information either.  By raising a bug including the list of deps(s) that the tool emitted, you give me the opportunity to manually determine the licenses for those dep(s) and update the fallback list accordingly.

**Q.** When the fallback list is updated, will there be a new release of tools-licenses that I have to upgrade to, to get the new fallback(s)?  
**A.** No - the fallback list is retrieved at runtime, so any updates to it will be picked up soon after they are made by all versions of tools-licenses.

**Q.** Doesn't that mean that tools-licenses requires an internet connection in order to function?  
**A.** Yes.  The [SPDX license list](https://spdx.org/licenses/) is retrieved at runtime too.

## `check-asf-policy` task

[See the `asf-cat` project's FAQ](https://github.com/pmonks/asf-cat/wiki/FAQ).