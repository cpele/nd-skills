# Sources and Limits

## What the pack is

A set of instructions for a coding agent. The instructions change how the
agent plans, reports, asks, and speaks. They aim at executive-function
barriers: starting, holding context, switching tasks, finishing, and
managing load.

## What the pack is not

- Not medical advice, a diagnosis, or treatment. The upstream README says
  the skills modify tasks, environments, and agent behavior, and that they
  are not medical advice.
- Not a replacement for professional support. `nd-emotion-regulation` says
  that, if you state a risk of imminent harm, local emergency or crisis
  help comes before task work.
- Not a guarantee of behavior. See below.

## Limits

**The agent can ignore the rules.** The skills are text that a language
model reads. A model may skip a rule, apply it at the wrong time, or
apply it too often. The static checks cover only the presence of rule
text. The upstream audit report says a forward test of real conversations
is still needed.

**Counts are a weak signal.** Skills that fire after 8, 10, or 5 turns
use a count as a stand-in for time and attention. See
[For Host Developers](for-host-developers.md).

**The always-on block uses context.** It adds about 30 lines to every
new session.

**Some skills assume a coding session.** Examples: `nd-selfmonitor` (shell
commands, commits), `nd-closuregate` (uncommitted changes), and
`nd-setshift` (error logs). The skill text speaks of "neurodivergent
developers" in places. Outside coding, some skills fit less well.

**The pack is built for ADHD and autism in its text.** Other
neurodivergent profiles may need other supports. You can turn a skill off
or edit it.

**Written claims in the skills were not checked.** The "Science basis"
sections of many skill files make statements about ADHD, dopamine, brain
regions, and research. They cite works such as Schwartz (2004), Sweller
(1988), and Kahneman and Tversky (1979), and one article by its PubMed
Central id. These are the upstream author's statements. This fork did not
verify them. A few are strong, for example claims that research shows a
specific effect on completion rates. Read them as the author's rationale,
not as established fact.

**Time rules are rules of thumb.** The 2.5 times rule in
`nd-time-blindness` and the 5:1 ratio in `nd-velocity-check` are
described in the skill files as rough or approximate.

## Where the ideas come from

According to the upstream README, the pack paraphrases task-support
concepts from these works. It bundles no source text, no diagnostic
assessment, and no personal profile.

| Source | Used for |
|---|---|
| Peg Dawson and Richard Guare, the *Smart but Scattered* series | Executive-skills model, interventions |
| Judith Kolberg and Kathleen Nadeau, *ADD-Friendly Ways to Organize Your Life* | Structure, support, strategy; launch points |
| KC Davis, *How to Keep House While Drowning* | Function-first, shame-free care of tasks |
| Tamara Rosier, *Your Brain's Not Broken Workbook* | Activation, emotional intensity |
| Megan Anna Neff, *Self-Care for Autistic People* | Burnout, regulation, scripting |
| Devon Price, *Unmasking Autism* | Masking, direct communication |
| University of Oxford, *NESTL Toolkit* | Inclusive, flexible, diagnosis-free adjustments |

The companion skill `biz-weekly-review` also names James Clear (motion
versus action, never miss twice) and Gary Keller and Gay Hendricks
(concentrate forces, four zones).

## License

MIT. See the `LICENSE` file in the repository. The copyright line names
the upstream author. This fork keeps it.
