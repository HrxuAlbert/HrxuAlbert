# *Haoran Xu*

**PhD researcher** · James Watt School of Engineering, University of Glasgow

I study how language models make decisions from incomplete or conflicting evidence. In my ongoing project [Fact2Act](https://hrxualbert.github.io/#projects), I trace what each agent saw and what it reported, then ask whether those reports justified the team’s final action. I’m exploring how these evaluations could guide reinforcement learning during post-training.

[Personal website](https://hrxualbert.github.io/) · [Google Scholar](https://scholar.google.co.uk/citations?user=0P97wsUAAAAJ&hl=en) · [Email](mailto:hr.xu.albert@gmail.com)

## Selected research

### Cherry-pick Override

I tested four LLM judges on 150 AVeriTeC claims labelled *Conflicting*. Depending on the judge, 21% to 48% of those claims received a one-sided verdict. The released prompts and cached predictions let readers reproduce the analysis without calling a model.

[2026 preprint](https://arxiv.org/abs/2606.07834) · [Code and data](https://github.com/HrxuAlbert/cherry-pick-override)

### Certifiable semantic agreement among LLM agents

We studied what a group of agents can certify when they agree on a verdict. In tests where the verdict stayed the same but the reasoning was altered, a simple lexical check detected the changes more reliably than our contrastively trained encoder.

[2026 preprint](https://arxiv.org/abs/2606.07316) · [CRSE / FBA Encoder](https://github.com/HrxuAlbert/FBA_ENCODER)

### Multi-round voting with incomplete scores

When voters evaluate different subsets of proposals, how should the group choose? We combined a network that estimates missing scores with an evolutionary game that models how voting strategies change across rounds.

[IEEE ICC Workshops · SecCPS 2026](https://doi.org/10.1109/ICCWorkshops63917.2026.11586390) · [Open manuscript](https://eprints.gla.ac.uk/388443/)

## Things I’ve built

**[L3 Research System](https://github.com/HrxuAlbert/L3-Research-System)** is a field guide to coordinating experiments, review and writing with one AI research partner. It includes a worked example and a local notebook for reusing lessons across projects.

**[Suishi 岁时](https://github.com/HrxuAlbert/suishi)** calculates BaZi (Four Pillars) charts from a birth time. You can search classical Chinese texts, check quotations in context and compare different readings of the same chart.

**[Work Planner](https://github.com/HrxuAlbert/Work-Planner)** is a local-first desktop app I built to schedule research tasks and keep a record of completed work. It uses Electron, React and TypeScript and stores the project history in SQLite.

**[LLM API Demos](https://github.com/HrxuAlbert/LLM-API-demos)** includes a paper-metadata extractor that checks outputs from three model providers against one JSON schema, alongside runnable examples of tool calling and multi-agent coordination.

[Email me](mailto:hr.xu.albert@gmail.com?subject=Project%20licensing) about commercial use of L3 Research System or Suishi.
