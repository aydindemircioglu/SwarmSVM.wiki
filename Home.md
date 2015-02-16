TODOs:

* Move the detailed comparison to other packages in the summary to "Related work". You already have the text.

* mlr's current capabilities are wrong. We support as baselearners: boosting, random forests, and some other stuff. For generic ensembles we support a) Bagging b) Stacking. Clustering is there, too.
Random subspaces not?

* I guess you need to define simple test(s) so people no they are up for the task. Something really simple they should be able to perform in very few hours.

* Which of the mentioned ensemble methods can ONLY be used for SVMs?

a) On this page we will outline our GSOC 2015 project proposal
IF THIS LINE IS HERE THE PROPOSAL IS NOT DONE YET!

b) We are willing to work with students and mentor other projects which deal with
"mlr - Machine Learning in R" if students have a different preference for another topic in machine learning / the software.
**Students then need to approach us soon enough so we can work on such a proposal together.**

## Implement several ensemble SVMs in mlr and improve mlr's handling of ensemble learners.

**Summary:** Implement several ensemble SVM learners in mlr and improve mlr to be able to handle ensemble learners in a systematic way.

**Description:** 
Ensemble learning is a powerful method to utilize the diversity of machine learning methods. An ensemble of learners is potentially able to outperform every one of its members. While in general this is well-known, the full power of ensembles, especially in applications, is still not often exploited. One of the reasons for this is that many software packages exhibit none or only rudimentary support for ensemble learning. For example, though there are several R packages capable of creating ensemble learners, like h2o (https://github.com/h2oai/h2o/tree/master/R/ensemble), nearly all of them specialize on specific ensembles only. For a list of these specialized packages see  http://blog.revolutionanalytics.com/2014/04/ensemble-packages-in-r.html

This is also true for mlr, one of the larger general-purpose machine learning libraries in R (see https://github.com/berndbischl/mlr for more information on mlr). Although mlr contains a variety of machine learning routines and supports basic ensemble methods like boosting and bagging, and furthermore a few basic building blocks like clustering and random subspace, mlr includes no ready-to-use ensemble learner. It is also missing an explicit, systematic approach for creating new ensemble learning methods.  

Goal of this project is to gather insight on how such a systematic support for ensemble learners can be achieved in mlr. This problem will be approached in a hands-on, step-by-step fashion and will focus on ensemble support vector machines (SVM). It will start by analyzing the key building blocks of several ensemble SVM learners, notably Divide-and-Conquer SVM (http://arxiv.org/abs/1311.0914), Clustered Support Vector Machines (http://jmlr.org/proceedings/papers/v31/gu13b.html) and Mixture of SVM Expert (see http://dl.acm.org/citation.cfm?id=638957). By implementing these blocks in mlr, it will be possible to add these methods as new learners to mlr. Finally, with this deeper understanding, defining a more general way of creating ensemble learners in mlr will be possible. 

**Related work:** 
* ??

**Potential tasks:** 
* Define several building blocks that are needed for ensemble SVMs, e.g. kernel k-means.

* Write several general ensemble aggregation methods like Nash votes and selection nets.

* Implement the above mentioned three ensemble SVM learner.

* From the gained experience, define a dedicated and extensible way to allow for easy creation of ensemble learners in mlr.

* Create new ensemble SVM methods in mlr.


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

* Using these new functions to create new ensemble SVM learners.

**Mentors:**

* Bernd Bischl https://github.com/berndbischl ([@](mailto:bernd_bischl {at} gmx {dot} net))

* Aydin Demircioglu https://github.com/aydindemircioglu ([@](mailto:aydin.demircioglu {at} ini {dot} rub {dot} de))
