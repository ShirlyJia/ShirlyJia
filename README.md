[![Shirly Jia, AI Technical Product Manager](./shirly-jia.jpg)](https://shirlyjia.github.io/)

**[Portfolio](https://shirlyjia.github.io/)** · [One-page PDF](https://shirlyjia.github.io/assets/Shirly-Jia-Portfolio.pdf?v=20261217) · [Tabular AI paper library](https://shirlyjia.github.io/paper-library/) · [中文主页](https://shirlyjia.github.io/?lang=zh)

I work on **tabular foundation models at LimiX**. I led product definition for the first SDK and API. My work starts with the decisions developers need to make and ends with tests that tell us whether a feature is ready to ship.

### Three decisions from my work

**[What should count as a correct cached prediction?](https://shirlyjia.github.io/#limix)**

Reuse should match a fresh prediction. Compression needs a quality comparison. Merging two caches can fail even when their column names match. I wrote separate acceptance criteria for all three.

**[Which part of the system fixed 36 answers?](https://shirlyjia.github.io/#evaluation)**

In a JevBench development replay, the system went from 189 to 225 correct answers out of 231. Comparing the top choice before and after the tabular model traced the entire gain to the new ranking.

**[Would I ship a model that fixed 11 mistakes and made 9 new ones?](https://shirlyjia.github.io/#regression)**

In a dialogue classification experiment, adding more examples improved the overall score but cut correct neutral predictions from 10 to 4 out of 20. I would keep the original setup as the baseline.

### Research in practice

I built a [research workbench](https://shirlyjia.github.io/#workbench) for model and applied research teams. Our reviews track what an experiment ruled out, when to reopen it and what engineering needs to reproduce it.

I also maintain a [searchable library of 560+ papers](https://shirlyjia.github.io/paper-library/) across six research areas. My [weekday briefing criteria](https://github.com/ShirlyJia/paper-library/blob/main/research/BRIEFING_PROMPT.md) explain how I compare a paper with its closest predecessor and decide what deserves a closer look.
