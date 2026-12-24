<!-- Generated from README.template.md by scripts/update_readme.py. Edit the template, not this file. -->
<div align="center">

# Vaidik Garg

Student developer · Java server work &amp; full-stack web

</div>

I'm a student who builds full-stack web projects and sends fixes to open source projects. **20 merged upstream PRs** so far, in Apache HugeGraph and Apache Fineract.

On [Apache HugeGraph](https://github.com/apache/hugegraph) I work on the Store module's query iterators: hashing `BackendColumn` by its bytes so union and intersection match identical rows, keeping limit-dedup keys intact through id-only projections, holding on to pending rows in the dedup iterators across query batches, and closing `MultiListIterator`'s sub-iterators when a query is cancelled early or a close fails. I reported most of these bugs as issues before fixing them.

On the [Apache Fineract back-office UI](https://github.com/apache/fineract-backoffice-ui) (Angular) I build and fix admin screens: editing scheduler jobs, configuring the SMS gateway, approving share dividends, and getting dates right in client records and the birth-date picker.

Outside upstream work I'm building [Study Vault](https://github.com/vaidikgarg-bit/study-vault), a course notes hub with generated quizzes and flashcards, on FastAPI and SQLite with a Tailwind front end.

## Upstream work

| Project | PRs | Focus |
| --- | --- | --- |
| [Apache HugeGraph](https://github.com/pulls?q=is%3Apr+author%3Avaidikgarg-bit+repo%3Aapache%2Fhugegraph+repo%3Aapache%2Fhugegraph-doc) | 6 merged · 0 open | Store module fixes: row hashing and dedup in scan iterators, id-only projections, MultiListIterator cleanup, and the tests around them.<br><sub>Latest: <a href="https://github.com/apache/hugegraph/pull/3445">#3445</a> — fix(store): harden MultiListIterator close and next</sub> |
| [Apache Fineract back-office UI](https://github.com/pulls?q=is%3Apr+author%3Avaidikgarg-bit+repo%3Aapache%2Ffineract-backoffice-ui) | 6 merged · 0 open | Angular screens: client dates, scheduler job editing, SMS gateway setup, share dividend approval.<br><sub>Latest: <a href="https://github.com/apache/fineract-backoffice-ui/pull/867">#867</a> — feat(audit): open audit entries and filter the trail on the server</sub> |
| [arshilkxwork/briefready-codewarriors](https://github.com/pulls?q=is%3Apr+author%3Avaidikgarg-bit+repo%3Aarshilkxwork%2Fbriefready-codewarriors) | 5 merged · 0 open | <sub>Latest: <a href="https://github.com/arshilkxwork/briefready-codewarriors/pull/27">#27</a> — Add Download brief button</sub> |
| [s-and-ai-ru-6/tips](https://github.com/pulls?q=is%3Apr+author%3Avaidikgarg-bit+repo%3As-and-ai-ru-6%2Ftips) | 0 merged · 5 open | <sub>Latest: <a href="https://github.com/s-and-ai-ru-6/tips/pull/35">#35</a> — R11-T030: Predict-then-verify exercise for git fetch -p</sub> |
| [arshilkxwork/Hacktober-Fest](https://github.com/pulls?q=is%3Apr+author%3Avaidikgarg-bit+repo%3Aarshilkxwork%2FHacktober-Fest) | 3 merged · 0 open | <sub>Latest: <a href="https://github.com/arshilkxwork/Hacktober-Fest/pull/12">#12</a> — Add the decision explorer and the decision page with its timeline</sub> |

## Open PRs

Open pull requests in upstream projects (refreshed automatically).

- [s-and-ai-ru-6/tips#35](https://github.com/s-and-ai-ru-6/tips/pull/35) — R11-T030: Predict-then-verify exercise for git fetch -p
- [s-and-ai-ru-6/tips#34](https://github.com/s-and-ai-ru-6/tips/pull/34) — R11-T029: Prerequisites checklist for git ls-files -t
- [s-and-ai-ru-6/tips#33](https://github.com/s-and-ai-ru-6/tips/pull/33) — R11-T028: Executable test for listing unpushed commits
- [s-and-ai-ru-6/tips#32](https://github.com/s-and-ai-ru-6/tips/pull/32) — R11-T033: Recovery walkthrough for git branch --contains
- [s-and-ai-ru-6/tips#31](https://github.com/s-and-ai-ru-6/tips/pull/31) — R11-T032: Before/after diagram for git clean -f -d

## Stats

<p align="center">
  <img src="assets/stats.svg" alt="Upstream contribution stats"/>
  <img src="assets/languages.svg" alt="Languages in my pull requests"/>
</p>

## Tools

Java · Python · TypeScript · JavaScript · Angular · FastAPI · SQLite · RocksDB · Tailwind CSS · HTML/CSS · GitHub Actions · Git

---

<sub>Auto-updated 2026-12-24 · [workflow](.github/workflows/update-readme.yml)</sub>
