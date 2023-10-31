[//]: # (Comment: Every Question in this list has two spaces at the end THAT MUST NOT BE REMOVED!!)

## Disclaimer

**The author and contributors to `tools-licenses` are not lawyers, and neither they nor `tools-licenses` itself provide legal advice. This is simply a tool that might help you and your legal counsel perform licensing due diligence on your projects.**

## General

**Q.** Are you an open source lawyer / why should I trust that you know anything about this stuff?  
**A.** **I am not a lawyer, and neither I nor this tool provide legal advice!**  But I did work for an [open source software foundation](https://www.finos.org/) (now part of the Linux Foundation) for some years, and as part of that role worked closely with the Foundation's legal counsel (an open source specialist) on matters including open source licensing, and more peripherally with other software license legals folks, the SPDX group, Linux Foundation staff, etc.  As a result I have a perhaps-slightly-more-than-layman's understanding of this space, but more importantly a very great appreciation for how critically important due diligence is when using / incorporating 3rd party open source software.

**Q.** If this isn't legal advice, what is the point of tools-licenses?  
**A.** To help expedite the _inherently manual_ open source license due diligence you (should) perform on your projects.

**Q.** Why aren't the same total license counts reported by the `licenses` and `check-asf-policy` tasks?  
**A.** Because some dependencies have multiple licenses, and the `check-asf-policy` task only uses the least restrictive one to categorise that dependency.

## `licenses` task

**Q.** I see some `Unlisted (<some text>)` licenses in the output. What does this mean?  
**A.** It means that the logic found some license text, but couldn't figure out which license it represented.  Please raise an issue [here](https://github.com/pmonks/lice-comb/issues/new?assignees=pmonks&labels=unknown+licenses&template=Unknown_licenses.md), including the full text of the `Unlisted (<some text>)` "license" shown in the output.

**Q.** Why is "public domain" not shown with an SPDX license identifier?  
**A.** Because there is no such SPDX license identifier.  Legally, "public domain" is not a licensing mechanism, and has substantial variance in legal meaning across different jurisdictions; it doesn't even exist as a legal concept in some countries (Germany, for example).  [This SPDX wiki page](https://wiki.spdx.org/view/Legal_Team/Decisions/Dealing_with_Public_Domain_within_SPDX_Files) goes into more detail.

[See also the `lice-comb` project's FAQ](https://github.com/pmonks/lice-comb/wiki/FAQ).

## `check-asf-policy` task

[See the `asf-cat` project's FAQ](https://github.com/pmonks/asf-cat/wiki/FAQ).