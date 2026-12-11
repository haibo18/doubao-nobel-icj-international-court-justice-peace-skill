# The International Court of Justice (ICJ / World Court): UN Principal Judicial Organ, Inter-State Dispute Settlement and Advisory Opinions

- Date: 2026-12-11 11:17 (Asia/Shanghai)
- Field: Peace (Peace Prize track)
- Status: Open — formal statement, NOT proved

> Honesty boundary: This repository records a topic dossier on a "promising
> Nobel candidate" for the current year. "Promising candidate" reflects public
> visibility and influence only; it is **not a prize prediction and does not claim
> original research**. The cloud runtime has no Lean toolchain or Mathlib cache,
> so `lake build` is not guaranteed; the `sorry` in `Topic.lean` does not mean
> a proof has been completed.

## Background

The International Court of Justice (ICJ, colloquially the "World Court") is the
principal judicial organ of the United Nations, seated at the Peace Palace in
The Hague, the Netherlands. It operates under the Statute of the International
Court of Justice, which forms an integral part of the UN Charter. Established
with the Charter at the San Francisco Conference in June 1945, the Court began
its work in April 1946, succeeding the Permanent Court of International Justice
(PCIJ), which had functioned in the same Peace Palace since 1922 (established by
the League of Nations in 1920).

The Court has a dual role: first, the **contentious function** — settling, in
accordance with international law, the legal disputes submitted to it by States;
second, the **advisory function** — giving advisory opinions on legal questions
referred to it by duly authorized UN organs and specialized agencies. The Court
is composed of 15 judges serving nine-year terms, elected independently by the
UN General Assembly and the Security Council, with one-third retiring every
three years; judges do not represent their national governments but act as
independent magistrates, and the Bench must reflect the world's major cultures
and principal legal systems. Contentious jurisdiction rests on the consent of
the parties (special agreements or declarations accepting compulsory
jurisdiction); when a State party has no judge of its nationality on the Bench,
it may appoint a judge ad hoc for the case.

Under Chapter VI of the UN Charter (peaceful settlement of disputes), the ICJ
provides a judicial, consent-based channel for resolving inter-State legal
disputes, alongside negotiation, mediation and arbitration, and is regarded as
a legal pillar for avoiding armed conflict. Note that the ICJ as an institution
has **not yet been awarded the Nobel Peace Prize**. This topic must also be
distinguished from the International Criminal Court (ICC), seated in The Hague:
the ICC, established by treaty and outside the UN system, tries individuals for
international crimes (war crimes, crimes against humanity, genocide), whereas
the ICJ adjudicates legal disputes between States.

## Proposition

This is an institutional–historical (peace / international-law) topic with no
mathematizable theorem. The open question can be stated as:

> Whether the consent-based, judicial ICJ dispute-settlement mechanism has over
> the long term reduced the risk that inter-State legal disputes escalate into
> armed conflict, and whether its judgments and advisory opinions have
> consolidated the predictability of international law and the normative standing
> of peaceful dispute settlement.

This proposition belongs to empirical and institutional assessment; this
repository offers no proof, and only marks the open goal with a placeholder
`sorry` in `Topic.lean`.

## Expected Contribution

- Document the ICJ's founding lineage (1945 Charter, 1946 operation, PCIJ
  predecessor), composition and dual functions as an institutional sample of
  judicial peaceful settlement between States.
- Provide a traceable official factual baseline for studying the relationship
  among legal settlement, political settlement and the avoidance of force.
- Clarify the division of labour between the ICJ (inter-State disputes) and the
  ICC (individual criminal responsibility) to avoid conceptual confusion.

## Limits and Risks

- ICJ jurisdiction rests on State consent; some States do not accept compulsory
  jurisdiction, and judgment enforcement relies on voluntary compliance and
  Security Council mechanisms, giving a "law without strong enforcement" limit.
- Caseload, backlog and Great-Power acceptance are shaped by the political
  environment; the deterrent effect cannot be quantified and should not be
  presented as an independent guarantee of peace.
- Whether the ICJ will be nominated for or awarded the Nobel Peace Prize cannot
  be verified (nominations are sealed for 50 years); this repository makes no
  prize prediction.
- This direction is an institutional topic and lacks a mathematical statement
  that Lean 4 could formalize; `candidateStatement` is a placeholder stub.

## References

1. ICJ official, "History and role of the Court" (English):
   https://icj-cij.org/sites/default/files/documents/the-court-at-a-glance-en.pdf
2. ICJ official, Chinese overview of the Court (dual functions, 15 judges,
   Statute status):
   https://icj-cij.org/sites/default/files/the-court-at-a-glance/the-court-at-a-glance-ch.pdf
3. UN Digital Library, "The International Court of Justice: Handbook" (set up
   June 1945, operating April 1946, distinction from the ICC):
   https://digitallibrary.un.org/record/4060802/files/1415365-EN.pdf
4. ICJ 50th-anniversary press release (signed San Francisco 1945-06-26, entered
   into force 1945-10-24, inaugural session April 1946 timeline):
   https://www.icj-cij.org/sites/default/files/press-releases/1/11401.pdf

## Repository Structure

```
.
├── README.md        # Chinese abstract (this file's counterpart)
├── README.en.md     # Line-aligned English abstract (this file)
├── Topic.lean       # Lean 4 open-problem stub (sorry = open goal, no proof)
├── lakefile.toml    # Lake config; lean_lib name NobelDaily
├── lean-toolchain   # leanprover/lean4:v4.37.0-rc1
├── .gitignore       # Ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md      # 0.1.0 initial entry (bilingual)
```

## License

This repository is released under the Apache-2.0 license; contents are a
compilation of public sources and do not represent any institution's position.
