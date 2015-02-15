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

mlr already contains a very powerful machine learning routines. But while ensemble methods like boosting and bagging are implemented, 
Furthermore, mlr allows for an easy way to resample the data. This is very similar to ensemble learning. What is missing are e.g. more advanced ensemble aggregation methods. 

There are other R packages, that specialize on different ensembles, e.g.
h2o (https://github.com/h2oai/h2o/tree/master/R/ensemble) contains some code for stacking,
for a short list see also http://blog.revolutionanalytics.com/2014/04/ensemble-packages-in-r.html

Fortunately, mlr already contains diverse clustering algorithms like fuzzy c-means.

implement mixture of experts, and where necessary introduce new functionality into mlr.

wrapped learner works already with bagging

double-bagged SVM.

In spirit the new functionality is similar to Benchmark Experiments.

The main focus of the task is to define a general way to be able to easily construct an ensemble, trying to be as general as possible. The power of this framework should be shown by implementing at least three of the ensemble SVMs algorithms from X.

You can study how this are used in Learner parameter definition here:

http://berndbischl.github.io/mlr/tutorial/html/create_learner/index.html

and how it is used for tuning here:

http://berndbischl.github.io/mlr/tutorial/html/tune/index.html

But it also has some current drawbacks and options for strong improvements, see the list of tasks below.

**Related work:** 
* Add section from our paper?
* Mention caret tuning?

**Potential tasks:** 
* Define several building blocks especially for ensemble SVMs. 

* Write several aggregation methods, the most basic one majority voting.

* Define an extensible way for ensemble learners.

* Implement some of the ensemble SVMs 



**Skills required:** 

* Interest in and some background knowledge of machine learning and support vector machines. Having successfully attended to an online course like Andrew Ng's 'Machine Learning' (see https://www.coursera.org/course/ml) is a good basis.  

* R programming

* Package development with devtools, testthat, roxygen2

* Basic git / github skills

* Being able to cooperate with a larger number of people on a larger software project. This requires skills in software engineering, communication and some diligence.

**Test:** Reproduce the numbers in paper X. Create a new ensemble like Y.

**Mentors:**

* Bernd Bischl https://github.com/berndbischl ([@](mailto:bernd_bischl {at} gmx {dot} net))

* Aydin Demircioglu https://github.com/aydindemircioglu ([@](mailto:aydin.demirciglu {at} ini {dot} rub {dot} de))
