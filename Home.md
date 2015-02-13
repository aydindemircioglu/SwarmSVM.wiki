a) On this page we will outline our GSOC 2015 project proposal
IF THIS LINE IS HERE THE PROPOSAL IS NOT DONE YET!

b) We are willing to work with students and mentor other projects which deal with
"mlr - Machine Learning in R" if students have a different preference for another topic in machine learning / the software.
**Students then need to approach us soon enough so we can work on such a proposal together.**

## Improving mlr's handling of ensemble learners.

**Summary:** Improve mlr to be able to handle ensembles.

**Description:** 
mlr is a powerful package for general-purpose machine learning in R. Read more details on it here and in its tutorial:
https://github.com/berndbischl/mlr

mlr already contains a very powerful machine learning routines. But 
There are other R packages, that specialize on different ensembles, e.g.
h2o (https://github.com/h2oai/h2o/tree/master/R/ensemble) contains some code for stacking,
for a short list see also http://blog.revolutionanalytics.com/2014/04/ensemble-packages-in-r.html

You can study how this are used in Learner parameter definition here:

http://berndbischl.github.io/mlr/tutorial/html/create_learner/index.html

and how it is used for tuning here:

http://berndbischl.github.io/mlr/tutorial/html/tune/index.html

But it also has some current drawbacks and options for strong improvements, see the list of tasks below.

**Related work:** 
* Add section from our paper?
* Mention caret tuning?

**Potential tasks:** 
* Defaults of Learner parameters can only be static constants. Allowing for data-dependent functions     would be much better. Eg for and SVM I might want to have the default function
gamma = 1/p, where p is the number of features. 

* Learners should encode whether a parameter can likely affect the predictive performance, the runtime, or is just "technical", e.g. a "verbose" parameter.

* Parameters should know their default box-constraints for optimization. Currently the user has to set these manually for a tuning run.

* Parameters should encode whether it is preferable to optimize them with a transformation, e.g. on a logscale. Eg. for the SVM again, we typically optimize C and gamma on a log2 scale from -15 to 15.

* Using the submodel trick in tuning:
https://github.com/berndbischl/mlr/issues/223


**Skills required:** 

* Interest in and at least a little bit background knowledge of machine learning / predictive modelling

* R programming

* Package development with devtools, testthat, roxygen2

* Basic git / github skills

* Being able to cooperate with a larger number of people on a larger software project. This requires skills in software engineering, communication and some diligence.

**Test:** Fork the package on [GH](https://github.com/berndbischl/mlr) and create a pull-request which implements a new learner. Or work on something simple in our issue tracker.

**Mentor:**

* Bernd Bischl https://github.com/berndbischl ([@](mailto:bernd_bischl {at} gmx {dot} net))

* Who else from our team?