# Development Garden

[Spatophillium](assets/development-garden.svg) is a generative portrait of the projects I work on. Each plant represents a project in my digital ecosystem. The panel combines a history of verified activity with a census of the work that exists today.

## Inside the Garden

**Releases, commits and merges** track verified events in the eligible repositories. Commits count attributed human work on the main branch. Merges count accepted pull requests in the Digital EcoSystem under its attribution rules.

**Source files, lines of code and docs** describe the current contents of nine repositories. Two files with identical bytes count once, even across projects. CLOC counts code lines after duplicate files are removed. A line repeated within a file still counts. The last column includes duplicate files. Removing or consolidating work can lower these numbers.

<!-- garden:begin -->
| Metric | Garden count | Before deduplication |
| --- | ---: | ---: |
| Source files | 660 | 778 |
| Lines of code | 101,854 | 112,105 |
| Docs | 378 | 425 |
<!-- garden:end -->

**Projects and activities** come from the DES (DigitalEcoSystem) catalog. Activities include work that is open or paused.

## How it updates

[DataBrag](https://github.com/BeerBelgio/DataBrag) checks the source data when the Garden refreshes. [DiGEST](https://github.com/BeerBelgio/DiGEST) draws the plants and the panel. The [Digital EcoSystem](https://github.com/BeerBelgio/Digital-EcoSystem) documents the counting rules.

The Garden shows the latest accepted snapshot. If a census is incomplete, the previous complete counts stay in place. Only aggregate counts from the census appear here. The artwork shortens large LOC values to one decimal place in thousands, dropping the remaining digits. This table keeps the exact counts.

Making weird sounds and glitchy grooves, meanwhile patching together a digital ecosystem · FUN IS A SERIOUS THING.
