[//]: # (Comment: Every Question in this list has two spaces at the end THAT MUST NOT BE REMOVED!!)

## General

**Q.** Are you an open source lawyer / why should I trust that you know anything about this stuff?  
**A.** **I am not a lawyer, and neither I nor this tool provide legal advice!**  But I did work for an [open source software foundation](https://www.finos.org/) (now part of the Linux Foundation) for some years, and as part of that role worked closely with the Foundation's legal counsel (an open source specialist) on matters including open source licensing, and more peripherally with other software license legals folks, the SPDX group, Linux Foundation staff, etc.  As a result I have a perhaps-slightly-more-than-layman's understanding of this space, but more importantly a very great appreciation for how critically important due diligence is when using / incorporating 3rd party open source software.

**Q.** If this isn't legal advice, what is the point of tools-licenses?  
**A.** To help expedite the _inherently manual_ open source license due diligence you (should) perform on your projects.

**Q.** Why aren't the same total license counts reported by the `licenses` and `check-asf-policy` tasks?  
**A.** Because some dependencies have multiple licenses, and the `check-asf-policy` task only uses the least restrictive one to categorise that dependency.

## `licenses` task

**Q.** How comprehensive and reliable is the license detection logic?  
**A.** While it makes a pretty good effort to find license information included in the published artifacts for a project's dependencies, and [falls back](https://github.com/pmonks/tools-licenses/blob/data/fallbacks.edn) on manually verified information when necessary, this logic is no substitute for a forensic software license compliance service (such as [WhiteSource](https://www.whitesourcesoftware.com/), [fossa](https://fossa.com/), [SourceAuditor](https://sourceauditor.com/compliance/index.php/legal-and-compliance-professionals/) etc.).  It is, however, substantially cheaper than those services i.e. free.

**Q.** Ok, but how does it actually work _technically_?  
**A.** It asks `tools.deps` to calculate the "lib-map" for your project (basically the entire transitive graph of dependencies your project has), downloads all of the artifacts for all of those dependencies, then scans each artifact for ["probable license files"](https://github.com/pmonks/tools-licenses/blob/1.0.36/src/tools_licenses/tasks.clj#L102).  The content of each of these "probable license files" is then read, and an attempt made to match the content of the file against the [SPDX license list](https://spdx.org/licenses/).  This is done on a file-type basis:
 * for `pom.xml` files, the `<license>` element(s) are parsed out, and the license name and/or URL are used for matching against the SPDX license list
 * for "freeform text" files (`LICENSE`, `COPYING`, `LICENSE.txt`, etc.), the code pulls out the first two non-blank lines of content in the file, and then uses regular expressions to match that text against official license names in the SPDX license list, plus a known set of [common "aliases"](https://github.com/pmonks/tools-licenses/blob/1.0.36/src/tools_licenses/spdx.clj#L90-L118).
 * there is also an [open enhancement request to process SPDX documents](https://github.com/pmonks/tools-licenses/issues/11), however this is currently low priority as the use of SPDX documents is almost unheard of in the Java and Clojure ecosystems (sadly...)

After all of that, if a given dependency still has no licenses detected (which can happen when they don't contain any "probable license files", a situation that is sadly more common in the Java and Clojure ecosystems than you might expect...), the tools falls back on a [manually curated map of dependency -> license associations](https://github.com/pmonks/tools-licenses/blob/data/fallbacks.edn).

**Q.** Why not use [SPDX's matching guidelines](https://spdx.dev/license-list/matching-guidelines/) for "freeform text" files? That seems like a more robust approach.  
**A.** [That is absolutely being considered](https://github.com/pmonks/tools-licenses/issues/10).  I'd love to hear your comments / thoughts / suggestions!

**Q.** The license task says "Unable to determine licenses for these dependencies", gives me a list of deps and then asks me to raise an issue [here](https://github.com/pmonks/tools-licenses/issues/new?assignees=pmonks&labels=unknown+licenses&template=Unknown_licenses.md). Why?  
**A.** That message appears when there is no identifiable license information in the dependency's artifacts AND the dependency has no fallback information either.  By raising a bug including the list of deps(s) that the tool emitted, you give me the opportunity to manually determine the licenses for those dep(s) and update the fallback list accordingly.

**Q.** When the fallback list is updated, will there be a new release of tools-licenses that I have to upgrade to, to get the new fallback(s)?  
**A.** No - the fallback list is retrieved at runtime, so any updates to it will be picked up soon after they are made by all versions of tools-licenses.

**Q.** Doesn't that mean that tools-licenses requires an internet connection in order to function?  
**A.** Yes.  The [SPDX license list](https://spdx.org/licenses/) is retrieved at runtime too.

**Q.** What if an artifact includes licenses from other software it depends upon / incorporates? Won't that be mis-reported as a license for the dependency that artifact is part of itself?  
**A.** If those licenses are placed in [probable license files](https://github.com/pmonks/tools-licenses/blob/1.0.36/src/tools_licenses/tasks.clj#L102), then yes they will.  Sadly the vast majority of JVM-ecosystem libraries (including Clojure libraries) don't yet use things like SPDX to express those kinds of more complex / nuanced licensing situations, so there's no automated way for a tool (any tool) to detect whether any given license fragment found in an artifact refers to that artifact or something upstream.  All I can suggest is that you treat dependencies that have multiple detected licenses as something that will need further manual investigation.

**Q.** But I'm using an upstream dependency that requires me to include their license in my derivative work; how should I handle this?  
**A.** For starters make it easy for someone to manually figure out that that's what's going on; you might have some explanatory text in your README, or place the upstream dependency's license text in some kind of "namespaced" folder structure, or wotnot.  You might also consider putting those license texts in [a file that `tools-licenses` doesn't scan for license fragments](https://github.com/pmonks/tools-licenses/blob/main/src/tools_licenses/tasks.clj#L102) (`NOTICES` is a good choice, for example).

## `check-asf-policy` task

**Q.** What is this?  
**A.** The [Apache Software Foundation](https://www.apache.org/) openly publishes [their 3rd party license policy](https://www.apache.org/legal/resolved.html) for open source projects that they host.  This provides those projects that contain, distribute, or depend upon other open source software published under other (non-Apache) licenses with legal guidance on whether those licenses are compatible with the Apache license.  This task attempts to check your project against that policy.

**Q.** But I don't intend to host my project with the Apache Software Foundation?  
**A.** That may be so, but you should still be carefully considering whether the restrictions (if any) that the licenses of 3rd party software that you include, distribute, or depend upon from your project are appropriate or not.  Those restrictions may place onerous burdens on you and/or the users of your project and/or be at conflict with the license you have chosen for your own project.  The ASF's policy can help with that due diligence, as it was constructed and is maintained by some of the most experienced Open Source legal folks in the industry.

**Q.** My project isn't Apache licensed, is this task relevant?  
**A.** In that case this task will be a lot less useful for you, as the Apache-2.0 license is the frame of reference for the ASF's policy (as all software hosted by the ASF must be Apache licensed), and license compatibility isn't necessarily symmetric ([here's a good primer on this](https://en.wikipedia.org/wiki/License_compatibility#Compatibility_of_FOSS_licenses)).  The task will still "do something", of course, it's just that you will need to interpret the information it provides for yourself and/or with legal guidance.
