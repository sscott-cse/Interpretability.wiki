Welcome to the Interpretability wiki!

Currently this page describes some related work and other ramblings.  The content should probably be reorganized and split into multiple pages, but that can happen later.

# Overview document

[Explainable AI](https://www.cc.gatech.edu/~alanwags/DLAI2016/%28Gunning%29%20IJCAI-16%20DLAI%20WS.pdf), David Gunning, DARPA.  Slides presented at IJCAI 16.  Very good high-level overview, across multiple dimensions.  

# Training via user interaction

[Principles of Explanatory Debugging to Personalize Interactive Machine Learning](https://dl.acm.org/citation.cfm?id=2701399), Kulesza et al., IUI 2015.  Presented principles guiding how an ML system should interact with a human user to refine a classifier.  Case study was on an automatic email classification system that explained its reasoning to the human user and accepted feedback to adjust its classifier.  Classifier was naive Bayes, but the principles are general.  Principles are similar in spirit to things we've discussed in meetings. 

# Visualization of features

[Generating Visual Explanations](https://arxiv.org/abs/1603.08507 "Clearly explaining a rationale for a classification decision to an end-user can be as important as the decision itself. Existing ap- proaches for deep visual recognition are generally opaque and do not output any justification text; contemporary vision-language models can describe image content but fail to take into account class-discriminative image aspects which justify visual predictions. We propose a new model that focuses on the discriminating properties of the visible object, jointly predicts a class label, and explains why the predicted label is appropri- ate for the image. We propose a novel loss function based on sampling and reinforcement learning that learns to generate sentences that real- ize a global sentence property, such as class specificity. Our results on a fine-grained bird species classification dataset show that our model is able to generate explanations which are not only consistent with an im- age but also more discriminative than descriptions produced by existing captioning methods."), Hendricks et al., 2016. 
