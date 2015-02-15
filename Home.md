a) On this page we will outline our GSOC 2015 project proposal
IF THIS LINE IS HERE THE PROPOSAL IS NOT DONE YET!

b) We are willing to work with students and mentor other projects which deal with
"mlr - Machine Learning in R" if students have a different preference for another topic in machine learning / the software.
**Students then need to approach us soon enough so we can work on such a proposal together.**

## Implement several ensemble SVMs in mlr and improve mlr's handling of ensemble learners.

**Summary:** Implement several ensemble SVM learners in mlr and improve mlr to be able to handle ensemble learners in a systematic way.

**Description:** 
Ensemble learning is a powerful method to utilize the diversity of machine learning methods. An ensemble of learners is able to outperform every one of its members. While in general they are well-known, their full power, especially in applications, is still not often exploited. One of the reasons for this is that many software packages exhibit none or only rudimentary support for ensemble learning. Though there are several R packages capable of creating ensemble learners, like h2o (https://github.com/h2oai/h2o/tree/master/R/ensemble), nearly all of them only specialize on specific ensembles. For a list of these specialized packages see  http://blog.revolutionanalytics.com/2014/04/ensemble-packages-in-r.html

This is also true for mlr, one of the larger general-purpose machine learning libraries in R (see https://github.com/berndbischl/mlr for details). Although mlr contains a variety of machine learning routines and supports basic ensemble methods like boosting and bagging, and furthermore a few basic building blocks like clustering, random subspace, a dedicated approach to allow for ensemble learning is missing.  

Goal of the project is therefore to implement several ensemble SVM learners.
implement mixture of experts, and where necessary introduce new functionality into mlr.

wrapped learner works already with bagging

Divide-and-Conquer-SVM (DCSVM)

double-bagged SVM.

In spirit the new functionality is similar to Benchmark Experiments.

The main focus of the task is to define a general way to be able to easily construct an ensemble, trying to be as general as possible. The power of this framework should be shown by implementing at least three of the ensemble SVMs algorithms from X.


**Related work:** 
* Add section from our paper?
* Mention caret tuning?

**Potential tasks:** 
* Define several building blocks that are needed for ensemble SVMs, e.g. kernel k-means.

* Write several general ensemble aggregation methods like Nash votes and selection nets.

* Implement some of the ensemble SVMs.

* From the gained experience, define a dedicated and extensible API to allow for easy cration of ensemble learners in mlr.

* Create new ensemble SVM methods by the newly generated API.


**Skills required:** 

* Background knowledge in machine learning and support vector machines and the interest to implement these in mlr. Having successfully attended to an online course like Andrew Ng's 'Machine Learning' (see https://www.coursera.org/course/ml) is a good basis.  

* R programming

* Package development with devtools, testthat, roxygen2

* Basic git / github skills

* Being able to cooperate with a larger number of people on a larger software project. This requires skills in software engineering, communication and some diligence.

**Test:** Reproduce the numbers in paper X. Create a new ensemble like Y.

**Mentors:**

* Bernd Bischl https://github.com/berndbischl ([@](mailto:bernd_bischl {at} gmx {dot} net))

* Aydin Demircioglu https://github.com/aydindemircioglu ([@](mailto:aydin.demircioglu {at} ini {dot} rub {dot} de))
