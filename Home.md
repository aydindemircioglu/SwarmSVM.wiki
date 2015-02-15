a) On this page we will outline our GSOC 2015 project proposal
IF THIS LINE IS HERE THE PROPOSAL IS NOT DONE YET!

b) We are willing to work with students and mentor other projects which deal with
"mlr - Machine Learning in R" if students have a different preference for another topic in machine learning / the software.
**Students then need to approach us soon enough so we can work on such a proposal together.**

## Implement several ensemble SVMs in mlr and improve mlr's handling of ensemble learners.

**Summary:** Implement several ensemble SVM learners in mlr and improve mlr to be able to handle ensemble learners in a systematic way.

**Description:** 
Ensemble learning is a powerful method to utilize the diversity of machine learning methods. An ensemble of learners is able to outperform every one of its members. While in general they are well-known, their full power, especially in applications, is still not often exploited. One of the reasons for this is that many software packages exhibit none or only rudimentary support for ensemble learning. Though there are several R packages capable of creating ensemble learners, like h2o (https://github.com/h2oai/h2o/tree/master/R/ensemble), nearly all of them only specialize on specific ensembles. For a list of these specialized packages see  http://blog.revolutionanalytics.com/2014/04/ensemble-packages-in-r.html

This is also true for mlr, one of the larger general-purpose machine learning libraries in R (see https://github.com/berndbischl/mlr for details). Although mlr contains a variety of machine learning routines and supports basic ensemble methods like boosting and bagging, and furthermore a few basic building blocks like clustering, random subspace, mlr includes no ready-to-use ensemble learner. It is also missing a systematic approach to allow for creating new ensemble learning methods.  

Goal of this project is to gather insight on how such a systematic support for ensemble learners can be achieved in mlr. This problem will be approached in a hands-on, step-by-step fashion and will focus on ensemble support vector machines. It will start by analyzing the key building blocks of several ensemble SVM learners, notably Divide-and-Conquer SVM (http://arxiv.org/abs/1311.0914), Clustered Support Vector Machines (http://jmlr.org/proceedings/papers/v31/gu13b.html) and Mixture of SVM Expert (see http://dl.acm.org/citation.cfm?id=638957). By implementing these blocks in mlr, it will be possible to add these methods as learners in mlr. With this deeper understanding, defining a more general way of creating ensemble learners in mlr will be possible. 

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

**Expected Results:** 
* Implementation of key building blocks of the Divide-and-Conquer SVM, Clustered Support Vector Machines and Mixture of SVM Experts. 

* Implementation of all three methods as separate learners in mlr. Reproduction of the numbers in the corresponding papers.

* Definition, and if time permits implementation, of a general way to support ensemble learning in mlr.

**Mentors:**

* Bernd Bischl https://github.com/berndbischl ([@](mailto:bernd_bischl {at} gmx {dot} net))

* Aydin Demircioglu https://github.com/aydindemircioglu ([@](mailto:aydin.demircioglu {at} ini {dot} rub {dot} de))
