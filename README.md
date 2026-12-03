# canva-hallmark-design-claude

A Claude skill for making slide decks, docs, reports and posters in Canva that look designed rather than generated. It adapts [Hallmark](https://github.com/nutlope/hallmark)'s design rules (MIT) for Claude's Canva connector:

- asks once for real material, audience, use and tone
- picks one of 50 named themes (palette, fonts, colour posture), or your Canva brand kit
- writes the outline itself under strict copy rules, then generates the design in Canva
- audits every page against a 10-point checklist and fixes what fails
- has a fresh subagent, one that hasn't seen the work, review every page again to catch anything the first audit missed, before handing back

## Install (Claude)

**Option 1: upload the zip**
1. Download [`canva-hallmark-design-claude.zip`](canva-hallmark-design-claude.zip).
2. In Claude, open the Skills section of your settings and upload the zip.

**Option 2: ask Claude to install it**
Paste this into any Claude chat:

> Please add the skill at https://github.com/Lukegibson560/canva-hallmark-design/blob/main/canva-hallmark-design-claude/SKILL.md to my Claude skills, exactly as written. Read the raw file, then use your skill-saving card if you have one. Otherwise zip it as canva-hallmark-design-claude/SKILL.md and give me the file to upload.

## Requirements

- Skills (and code execution) turned on in Claude.
- The Canva connector connected, so Claude can create and edit designs. Without it, the skill still produces a paste-ready outline and design brief for Canva's own AI.

## Credits

Design rules and themes from [Hallmark](https://github.com/nutlope/hallmark) by nutlope, used under the MIT License.
