ScrAPD 3 was a major update, mostly because we decided to update the format of the data set. While the upgrade went fairly smoothly overall, some problems popped-up shortly after the deployment. This document is an attempt to inventory the issues we identified and find a way to prevent them in the future.

## ScrAPD

No major problems were detected with ScrAPD 3. However a deeper analysis revealed that a missing feature in the models will prevent the update of existing fatalities. 

* https://github.com/scrapd/scrapd/issues/219

The developer documentation contains some minor mistakes that should be fixed with the next patch update (i.e. 3.0.1)

## Data sets

While the [migration process](https://github.com/scrapd/datasets/wiki/ScrAPD-2-to-3-migration) had been well defined and tested, at the end of the process, a [bug in the merger](https://github.com/scrapd/datasets/commit/fc5631a8418a8404df959d0bdf0f63b5e1aa070a) created invalid data sets.

We forgot to update the [Socrata importer](https://github.com/scrapd/datasets/commit/eced64e64135ddd17867519b831c1c6cddfbce68), which cause archive view to render incorrectly.

## ScrAPDviz

When upgrading the dashboard to be able to consume the ScrAPD 3 format, a bunch of things slipped through:

### Home page

* The home page got updated with new info, but we forgot to alternate the images to stay consistent with the style we defined.
  * https://github.com/scrapd/scrapdviz/commit/db7299a2d794f05c310f7dc366f9ce2251a299a3

### APD view

* The date sort feature in the grid still used the old attribute (with a capitalized letter) and the function filtering the data by data did not get updated at all.
  * https://github.com/scrapd/scrapdviz/commit/02b09855cdf9f113359333e99b0af152d7a2f4eb
* The case number link, pointing to an APD report did not get updated, removing the ability to read the full report. 

### Archive view

* The "Type", "Cause" and "Year" graphs did not get updated to consume the new format.
  * https://github.com/scrapd/scrapdviz/commit/d67fde50274ef56271b91d871030f17cb546f92f