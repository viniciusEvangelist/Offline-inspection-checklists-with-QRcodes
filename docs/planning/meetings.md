# Meeting notes

<!-- One section per meeting, newest first: date, who attended, what was discussed and decided, and action items with an owner. Keep each one short. -->

## 2026-12-22

**Attendees:** Vinicius Evangelista and Geovanna Medeiros

**Topic:** how to write the requirements ([issue #9](https://github.com/viniciusEvangelist/Offline-inspection-checklists-with-QRcodes/issues/9))

These notes were written after the meeting, based on the guide that Vinicius presented ("Guia para escrever os requisitos").

**Discussed**

- **Where the requirements go:** the same material serves section 4 of the vision document and the [requirements page](../requirements.md) of this site.
- **Starting point:** section 1 of the vision document, the README and the [roadmap](roadmap.md).
- **Structure:** five levels, from user profiles down to acceptance criteria. Each item belongs to one in the level above, so every criterion can be traced back to the problem.
- **Functional and non-functional requirements:** both must be testable, and they say what the system does, not how it is built. Technical choices go into an ADR.
- **User stories:** "As a &lt;profile&gt;, I want &lt;action&gt; so that &lt;benefit&gt;", with 3 to 6 acceptance criteria that cover the error cases too.
- **Priorities:** MoSCoW. A requirement is a Must if the product does not solve the problem without it.

**Action items**

- [ ] Write the requirements, following the order in the guide: profiles, elicitation techniques, scenarios, functional and non-functional requirements, stories with acceptance criteria, then priorities and milestones. (Geovanna, #9)
- [ ] Choose the elicitation techniques together. (both)
- [ ] Review the requirements together before the pull request. (both)
