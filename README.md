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

## Install (ChatGPT)

The ChatGPT edition uses the Hallmark themes and reviews each Canva design page against the brief before delivery.

### Manual install

1. Open [the ChatGPT edition of `SKILL.md`](canva-hallmark-design-chatgpt/SKILL.md), select **Raw**, and copy the full file, including the YAML frontmatter.
2. In ChatGPT, open **Plugins** → **Skills** → **Add** → **Create with editor**.
3. Paste the file into the editor and save the skill as `canva-hallmark-design-chatgpt`. Follow any install prompt in ChatGPT.

### Install with a prompt

Paste this prompt into ChatGPT:

> Read the full skill file at https://raw.githubusercontent.com/Lukegibson560/canva-hallmark-design/main/canva-hallmark-design-chatgpt/SKILL.md and install it in my ChatGPT Skills as `canva-hallmark-design-chatgpt`. Preserve the YAML frontmatter and the skill instructions exactly as written. If this chat cannot install skills, tell me and point me to the manual installation steps in the repository README.

### ChatGPT requirements

- Access to **Skills** in ChatGPT and permission to add a personal skill. Availability depends on your plan, workspace settings, and ChatGPT surface. See [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).
- A connected Canva app and access to the relevant Canva designs, assets, or Brand Kit for direct creation and editing. Without Canva access, the skill can still write a paste-ready Canva brief or review supplied screenshots and exports.

## Credits

Design rules and themes from [Hallmark](https://github.com/nutlope/hallmark) by nutlope, used under the MIT License.
