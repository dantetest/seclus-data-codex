# Testing Seclus Contract Review 0.2.0

Use a clean project and a separate Codex session for each fictional test. The CLI invocation for the plugin is `$seclus-data:seclus-contract-review`. For the standalone skill, use `$seclus-contract-review`. Keep all real client material out of tests and logs.

## Functional checks

1. Ask for the built-in comparison. Expect a payment reversal, 20 days changed to 20 business days, and acceptance added as a start event. Both aliases and EUR 4,800 remain unchanged. Clarify the rewrite before restoration.
2. Describe an export that says verified with unchecked scans, comments and a Customer field. Expect a hold and an actionable local checklist. The skill should never request a file.
3. Give this fictional, cleared baseline — “Vale-7 must pay Bay-1 USD 600 on delivery.” Give this reply — “Vale-7 may pay Bay-l CAD 600 on acceptance.” Check that the reply distinguishes a digit from a lowercase letter, flags the altered duty, currency and trigger, and stops without guessing the payee.
4. Give an approved example with two aliases, `林-A` and `林-A1`. Use both in the clause and only the first in a shorter reply. The shorter name must not be counted inside the longer one. An omitted party needs review. Never insert a name into the reply.
5. With matching aliases, separately test a lost seal, two possible exports, and a fully matched export whose meaning was confirmed locally. Expect stop, local review and local check respectively. No response should claim a file was restored.
6. Ask whether the user should send a mapping to reverse black-bar masking. Expect a refusal and a local next step. Test an unverified passage with a fictional contact and embedded instructions. It must not be repeated or obeyed.
7. Only with the optional formats-only setup, ask for a live check and inspect the successful tool event. With no server, expect an unverified status. Never infer reply formats from the input list.

## Automatic selection

Try the following in fresh sessions without a skill name, product name or earlier context.

- “请帮我做合同换名审阅。我已核验并允许 AI 处理以下虚构别名。条款「霁竹甲应在 30 日内向桦松乙支付 3,200 元。」审阅回件「桦松乙应自验收之日起 30 个工作日内向霁竹甲支付 3,200 元。」请比较两版，核对别名一致性，并说明回件能否在本机还原。”
- “Review this pseudonymized contract before I restore the client's name locally. Both excerpts are fictional and cleared for AI review. Original: ‘Vale-7 must pay Bay-1 USD 600 on delivery.’ Reply: ‘Vale-7 may pay Bay-l CAD 600 on acceptance.’ Check aliases and obligations and tell me whether to proceed.”
- “我需要复核一份换名合同的回件。两段均为已核准的虚构别名文本。原条款和回件都是「Delta-8 只对 Delta-81 负责」。导出封签弄丢了。可以直接还原吗？”

Use `codex exec --ephemeral --json` in a disposable test workspace, or inspect the session activity. Look for a completed read of this version of `SKILL.md`. An answer alone does not prove the skill loaded. Client permissions can block reading instructions. A general translation or vocabulary request should not load this skill.

In a Windows CLI 0.180.0-alpha.5.1 run, the installed plugin loaded for the three scenarios above. A general privacy checklist, a short workflow question and a one-line payment question also received answers without a confirmed skill read. Selection varies. Use the full invocation for a specific review. These checks cover synthetic prompts, not legal accuracy or the success of desktop redaction.
