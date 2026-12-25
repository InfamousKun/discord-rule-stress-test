---
name: discord-rule-stress-test
description: Tests Discord server rules against realistic edge cases to find loopholes, vague wording, contradictions and gaps, then rewrites the weak rules. Use whenever someone shares server rules, asks for a rules review, is launching a server, or says members keep arguing about or getting around a rule.
metadata:
  author: infamouskun
  website: https://linktr.ee/infamouskun
---

# Discord Rule Stress Test

Find the weak points in a rule set before a difficult situation does.

## Inputs

- The current rules
- Optional: server topic, size, age range, languages, punishment policy and past disputes

If there are no rules yet, ask what the server is for, draft a short starter set, then test it.

## Process

1. **Restate each rule** as a plain test: what is allowed and what is not. If you cannot, the rule is too vague.
2. **Create edge cases.** Use the lenses below and pick those that suit the server. Make each case something that could happen this week.
3. **Judge each case twice,** once as a strict moderator and once as a lenient one. If they reach different results from the same wording, the rule has a consistency problem.
4. **Rate the weakness:**
   - **High:** could allow harm, or lead to clearly unfair punishment
   - **Medium:** likely to cause arguments or uneven enforcement
   - **Low:** a wording issue with little practical effect
5. **Rewrite only what failed.** Short rules are read and long ones are not, so prefer sharper wording to extra rules.
6. **Retest the rewrite** against the same case, and check that it does not ban something harmless.

## Lenses

| Lens | Question |
|---|---|
| Wording | Which terms could two people read differently? |
| Technicality | Can someone obey the text and defeat its purpose? |
| Place | Does it cover DMs, voice, threads, nicknames, avatars and statuses? |
| Format | Does it cover images, links, edits, reactions and AI-generated content? |
| People | Does it apply equally to staff, boosters, friends and bots? |
| Overreach | Could it punish normal, harmless behavior? |
| Conflict | Does it contradict another rule? |
| Enforcement | Can moderators see the behavior and know the consequence? |

## Output format

```markdown
# Rule Stress Test

**Overall:** [one-sentence verdict]
**Fix first:** [the most important issue]

## Findings
### [Rule number and name]: [High / Medium / Low]
- **Current wording:** "[quote]"
- **Edge case:** [realistic scenario]
- **Problem:** [why the rule fails]
- **Suggested wording:** "[rewrite]"

## Missing coverage
[Gaps that matter for this server]

## Rules that passed
[List]

## Clean copy
[Full revised rule set, ready to paste]
```

Order findings by severity. Report every high issue, and group minor ones together.

## Limits

- Describe loopholes at the level needed to fix them. Do not give instructions for evading moderation, bots or bans.
- Keep the server's intent and tone. Recommend a change in policy separately, and do not slip it into a rewrite.
- Server rules sit under Discord's Terms of Service and Community Guidelines. Flag a rule that appears to permit something Discord prohibits, and suggest checking the current official text.
- This is a review of community rules, not legal advice.

## Example

**Input:** "Rule 3: No spam."

**Output (shortened):**

> ### Rule 3, No spam: Medium
> - **Edge case:** A member posts one stream link in six channels, once each.
> - **Problem:** A strict moderator sees spam and a lenient one sees six single posts.
> - **Suggested wording:** "Don't flood channels or post the same content in more than one channel. Share your own links only in #self-promo."

---

Created by **infamouskun** · [linktr.ee/infamouskun](https://linktr.ee/infamouskun)
