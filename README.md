# Applied AI Solutions for Business and Technology<br>

## Hrithik Reddy Badalwar<br>

**Applied AI for Business Learning Portfolio - Hands-On Projects**<br>
Seven projects, one skill set: taking data from raw form to a tested, explained model.<br>

---

## What I Can Do After This Course

Each skill below is backed by a project in this portfolio.<br>

- [x] **Build an end-to-end ML pipeline** with a proper train/test split, cleaning, encoding and scaling, then tune and save the model (Project 1)<br>
- [x] **Judge a classifier honestly** using a confusion matrix, precision, recall, F1 and ROC-AUC instead of accuracy alone (Project 2)<br>
- [x] **Handle multiclass problems** with one-vs-one and one-vs-rest strategies (Project 2)<br>
- [x] **Train and tune SVMs**, including fixing convergence with feature scaling and searching `C` and `gamma` (Project 3)<br>
- [x] **Control overfitting in trees** and build an ensemble by hand (Project 4)<br>
- [x] **Decide when dimensionality reduction is worth it** by comparing PCA, t-SNE, LLE, MDS and LDA on both quality and speed (Project 5)<br>
- [x] **Train a neural network responsibly** with a learning-rate sweep, early stopping, checkpoints and TensorBoard (Project 6)<br>
- [x] **Turn raw text into a working classifier** with tokenizing, stopword removal, stemming and Bag-of-Words, and demo it in an interactive widget (Project 7)<br>

---

## Projects Completed

Projects completed in this course:<br>

* Project 1 Chapter 1: Machine Learning Review<br>
* Project 2 Chapter 3: Classification<br>
* Project 3 Chapter 5: Support Vector Machines<br>
* Project 4 Chapter 6: Decision Trees<br>
* Project 5 Chapter 8: Dimensionality Reduction<br>
* Project 6 Chapter 10: Artificial Neural Networks<br>
* Project 7 Chapter 16: Natural Language Processing<br>

---

## Key Results

* **Project 1:** California Housing price model. The tuned Random Forest reached a test RMSE of about **41.6k**, compared with a cross-validated RMSE of about 69.8k for plain Linear Regression.<br>
* **Project 2:** MNIST digit detectors. The dummy classifier scored **90.9%** accuracy without learning anything, so I used precision, recall and F1 instead. The digit-5 detector had precision 0.837 and recall 0.651, and the digit-3 detector had precision 0.911, recall 0.655, F1 0.762 and ROC-AUC 0.960. A Random Forest reached an F1 of 0.927. For multiclass SGD, scaling the inputs raised cross-validated accuracy from about 86.7% to about 89.7%.<br>
* **Project 3:** Wine classification. Scaling lifted a LinearSVC from 91.0% to 97.7%, and the tuned RBF SVM reached **97.8%** on the test set.<br>
* **Project 4:** Moons dataset. A tuned tree scored **85.95%**, and a hand-built forest of 1,000 trees voting together scored **87.3%**.<br>
* **Project 5:** PCA on MNIST. SGDClassifier trained about **4.2x faster** (2 min 10 s to 30.7 s) and improved from 87.4% to 89.59%, while the Random Forest got slower (45 s to 2 min 8 s) and less accurate (97.05% to 94.88%).<br>
* **Project 6:** Keras MLP (784-300-100-10) reached **97.83%** test accuracy.<br>
* **Project 7:** SMS spam filter reached **98.12%** accuracy, with spam precision 0.97 and recall 0.89. Only 4 real messages were wrongly flagged out of 966.<br>

---

## Reflection

### What I learned across all modules<br>

The big idea was that every model needs a fair way to be judged. In Project 2, accuracy looked fine even for a model that mostly guessed the majority class, so I learned to rely on precision, recall, F1 and ROC-AUC, and to read the confusion matrix to see where mistakes really happen.<br>
Project 3 showed me that an SVM can fail for a simple reason like unscaled features, and Project 4 showed that a decision tree must be limited with settings like `max_depth` and `max_leaf_nodes` or it will memorize the training data.<br>
In Project 5 I learned that PCA and t-SNE are different tools: PCA is linear, deterministic and fast, while t-SNE is non-linear and randomized, which makes it good for pictures but not for preprocessing. I also saw that PCA has to be tested for each model, because it helped SGDClassifier and hurt the Random Forest.<br>
In Projects 6 and 7 I learned how a perceptron grew into a multi-layer network (a single perceptron cannot solve XOR), how to train a network safely, and how stemming and binary Bag-of-Words turn text into numbers.<br>

### Skills I developed<br>

* **Data preprocessing:** cleaning, encoding, scaling, stratified splitting, tokenizing, stopword filtering, stemming and binary Bag-of-Words with bigrams<br>
* **Model tuning:** grid search, randomized search, cross-validation, learning-rate search, dropout and early stopping<br>
* **Model evaluation:** confusion matrices, precision, recall, F1, ROC-AUC, RMSE and comparing training with validation results<br>
* **Visualization:** decision boundaries, ROC curves, t-SNE and PCA plots, training curves, TensorBoard, a Graphviz pipeline diagram and an interactive prediction widget<br>

### How these projects prepare me for real-world ML tasks<br>

These projects gave me practice with the full workflow that real ML work follows, from preparing data and choosing a model to evaluating it and explaining the result.<br>
The applications I studied, such as credit risk assessment and loan approval, clinical diagnosis, credit scoring, demand forecasting, digit recognition for reading cheques and spam filtering, are real business and technology problems. In those settings I now know to ask which kind of error is more costly, whether a model can be explained to a customer or regulator, and whether a more complex technique is actually worth its cost.<br>

---

## AI Statement

I used **Google Gemini** as a supporting tool, mainly to understand code and to get unstuck, and I always reviewed and ran the results myself.<br>
In the classification project it helped me generate and understand the code for the classifiers, cross-validation, confusion matrix and ROC curve, and it explained how the models and evaluation methods work. In the SVM project it helped me understand the concepts, fix errors, and understand feature scaling, kernelized SVMs and hyperparameter tuning in simple terms. In the decision tree project it helped me research and understand the code, debug problems and solve coding issues.<br>
In the dimensionality reduction project it helped me fix errors and understand the timing results, and in the neural network project it helped me resolve the TensorBoard error and create the network visualization. In the NLP project it helped me understand concepts such as stemming and the different stemming methods, and it helped with a few programming difficulties for the plots, the flowchart and the widget.<br>
The main implementation, model evaluation and written explanations in each notebook are my own work.<br>

---

## Link to the Project Notebooks

* [Link to Project on Google](https://drive.google.com/drive/folders/1QhB7LFKeEVN5yNUpdPlBiusQHggb_483?usp=sharing)<br>

---

**Hrithik Reddy Badalwar**<br>
