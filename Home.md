# Welcome to the mriqception wiki!

# Welcome to the mriqception wiki!

_1 page with how-to usage - line by line examples
for every step, do an explanation w/requirements(you must have done xyz...it does this)
what arguments require, what format
copy all the docstrings - functions being used_

# Introduction

## Why mriqception exists

The goal for this Neurohackademy 2019 project is to provide context for the <a href="https://github.com/poldracklab/mriqc">MRIQC</a> image quality metrics (IQMs) shown in the group reports, by showing the distribution of IQMs for your data plotted relative to a larger set of anonymized IQMs pulled from the <a href="https://www.biorxiv.org/content/10.1101/216671v1">web API</a>.

### Why is this useful?
As described in the MRIQC documentation, many of the IQMs calculated are "no-reference" metrics. "A no-reference IQM is a measurement of some aspect of the actual image which cannot be compared to a reference value for the metric since there is no ground-truth about what this number should be." [link](https://mriqc.readthedocs.io/en/stable/measures.html) Therefore, it can be difficult for users to get a sense of how their data quality compares to normative data quality. For example, it's easy to see if



<a href="https://mriqc.readthedocs.io/en/stable/measures.html">MRIQC IQMs</a>
provides information about how scans for participants in your sample compare to the sample mean in terms of image quality, but it can be hard to know whether the values you are seeing in your data are normative/good or not.


## What mriqception does

Takes user IQMs from MRIQC and plots them relative to IQMs pulled from the 200k+ images in MRIQC web API (we're going to call those  "normative" IQMs).

## What mriqception does NOT do

Like <a href="https://github.com/poldracklab/mriqc">MRIQC</a>, mriqception is descriptive rather than prescriptive.
mriqception does not tell you whether your IQMs are "good" or not. It simply shows you how the IQMs from your sample compare to other users' data, as an additional decision-making tool for your QC process and as a way to quickly compare how image quality in your dataset compares to other datasets. What you do with that information is up to you!

# How to use mriqception

2.
3.
4.
5.
6.

## Requirements

1. You must have run <a href="https://github.com/poldracklab/mriqc">MRIQC</a> on your data least at the group level, and generated group .TSV files for each modality (T1w, T2w, BOLD) you want to look at. These are named something like `group_t1w.tsv` and/or `group_bold.tsv`, and should be located in /<PATH TO YOUR BIDS DIRECTORY>/derivatives/mriqc/
2. <ADD OTHER REQUIREMENTS HERE>
3. <ADD OTHER REQUIREMENTS HERE>

## Functions

<ADD FUNCTIONS USED, W/EXPLANATIONS, HERE>





# Future

## Features to add

* Display "normative" datapoints colored by crowdsourced ratings for that image (_Exclude, Poor, Acceptable, Excellent_), if available from the web API.
* Ability to automatically get relevant acquisition parameters from the BIDS dataset JSONs and plug them into the web API query, rather than the user having to manually input them.
* Query web API by additional conditions and combinations of parameters (currently only works with a limited number).
* Integrate with <a href="https://github.com/poldracklab/mriqc">MRIQC</a> to plot IQMs from the web API as part of the group HTML reports from MRIQC?

* _Probably not feasible given that MRIQC doesn't have or push this information afaik but it would be nice to be able to look at web API data from only certain populations, i.e., child or clinical samples, which may have different ranges of "normative" values for certain IQMs (i.e., those impacted by motion).

## How to contribute

<ADD INSTRUCTIONS FOR CONTRIBUTORS HERE>

# Resources

<a href="https://github.com/poldracklab/mriqc">MRIQC</a>
<a href="https://mriqc.readthedocs.io/en/stable/">MRIQC documentation</a>
