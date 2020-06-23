Welcome to the `breakaway` wiki! It's a work in progress, and if you have a question or would like more follow-up, send me an e-mail and I will do my best to expand this documentation.

If you've been redirected here from an e-mail, it's because I get far too many questions about breakaway than I can answer individually. I apologise I cannot respond to you personally, but I hope you find the answer to your questions here.

# Frequently asked questions


- **What's the best richness index?** #87

`breakaway`! TODO(AW)

- **How do I get the output of `breakaway` on `phyloseq` objects in tabular format?**

Use `summary`, e.g., `GlobalPatterns %>% subset_samples(SampleType == "Soil") %>% breakaway %>% summary` will produce a table for you. (`GlobalPatterns` is a default data set that comes with `phyloseq`)

- **Occasionally breakaway's confidence intervals are very large. Why does this occur and is it a problem?** (Issue #64)

A large standard error on a single richness estimate indicates that we can't very precisely estimate the total species richness in that sample. Large confidence intervals occur because species richness estimation is an extrapolation problem, where we extrapolate off the range of the data (in this case, the frequency counts). There is a lot of uncertainty, and a high variance/standard error in these estimates.

Furthermore, the species richness estimates that `breakaway` implements are all asymptotically normally distributed, but in finite samples we the distribution is more skewed. For this reason, we show a log-normal approximation. Note that although it's unappealing to have so much error, this is a correct mathematical assessment of how uncertain each individual species richness estimate is.

However, each individual samples' species richness doesn't matter too much for most scientific questions of interest. Typically folks are interested in doing inference on whether diversity changes across a category/treatment/experiment, and they're going to be using all of the samples together -- I wrote `betta()` for doing this sort of modeling. The overall uncertainty in the inference problem is much less than the uncertainty in the individual estimation problems.

If you plug in all of your richness estimates into `betta()`, the samples with a large standard error will be given less weight in the regression than samples with small standard errors on their richness estimates. This is the behaviour we want, because while that sample contains some information, the standard error is telling us that the richness estimate may not be as reliable as other samples' estimates, and we should downweight the importance of that observation relative to observations would smaller standard errors on their richness estimates.

- **How I interpret the output of `betta`?**

Check out my response to Issue #66 for some guidance

- **What is the difference between breakaway, CatchAll and the objective Bayes methods?**

coming soon... TODO(AW)

- **How do I choose a cut-off?**

The cutoff controls how ...TODO(AW)

Regarding changing the cut-off -- this is a very reasonable thing to do when trying to get the best richness estimate possible for a specific sample. However, if you are going to use `betta()`, I recommend against tinkering with cutoff arguments, since with many samples, it all comes out in the wash, so to speak -- i.e., the central limit theorem kicks in and no single sample's cutoff choice will overly influence your results.

Note that "ignoring requested cutoff; it's too low" warnings are not bad, and they don't necessarily indicate model misspecification or cause for alarm. They just indicate that the frequency count table is "short", which means there is not a lot of data for estimating the number of missing species. I wrote in that warning to remind users not to overinterpret the total richness estimates -- essentially I want people to exercise caution and understand that there are uncertainties inherent in estimating species richness.

- **Breakaway has selected mixed poisson or negative binomial models for all my samples. Why?** (#74)

By default breakaway will try to fit a Kemp model, and only if no Kemp models will fit will it go to a different model. You can specify a less well fitting model by just running, e.g., chao_bunge(ps) instead of `breakaway`(ps) where ps is a phyloseq object or similar, but `breakaway` does everything it can to make a Kemp model fit and there's no way to fix this as a user, unfortunately.


If a frequency count ratio approach is not possible, `breakaway` attempts to fit the Chao-Bunge estimator described here: https://www.ncbi.nlm.nih.gov/pubmed/12229987

The Chao-Bunge estimator is based on a negative binomial model, and it's a moment-based estimator.

That estimator doesn't necessarily converge. If it doesn't converge, breakaway fits a Poisson model using maximum likelihood.

Let me know if this doesn't answer your question -- I'm happy to provide more

- **If my models do not have reasonable fits is the estimate still usable? Is it still better than just using observed richness?**

Yes -- definitely much better (unless the model is doing something absolutely wild like the fitted observations are way off the trend -- I think I've caught almost all of these cases by now but please post an issue if you see this!). Using the observed richness doesn't account for bias or variance at all, so even a bad bias correction and a small variance (which can come out of an unreasonable model) is better than that!

- **Where can I learn more?**

    - Lectures on alpha diversity
    - Lectures on breakaway
