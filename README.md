# Garbage Image Classification

Target: Artificial Intelligence journal or IDA journal (AI journal preferred) [link](https://docs.google.com/spreadsheets/d/12j01rtN6pbOKybXzvABCTssoVdeG-Fxki3ZVAOTSq-c/edit#gid=1140775616)

[Overleaf latex](https://www.overleaf.com/7739747583dnvqwdnzvssc#8865b6) | [Meeting Guidelines](https://docs.google.com/document/d/1ogRy9v5nPdGfNsIqsoRxBGxaHifmu7xXGjRd0MUOqI8/edit)

### Steps To Run the Yolo Script
 1 Download the YOLO-Folder from the drive link [https://drive.google.com/drive/u/2/folders/1oBcpRkJB-ynJfzuPlxb1l7h8MyNVKGIo] THE DATASET PATH HAS BEEN ALREADY MENTIONED IN THE POTENTIAL DATASET HEADING UNDER WHICH A TABLE WAS MADE
 
 2 THE TWO NOTEBOOKS NAMED KFOLD-YOLO-V8 AND KFOLD-YOLO-V9 ARE THE NOTEBOOKS THAT NEED TO BE RUNNED AND ALSO THEIR LINK WAS ALSO PROVIVED IN THE NOTEBOOKS HEADING
 
 3 DATA.YAML FILE IS PRESENT IN GITHUB AS WELL AS IN THE ALL_DATA FOLDER , INSIDE THAT THE TRAIN AND VALID REMAINS UNTOUCHED , THEY WONT AFFECT THE RUNNING PROCESS AND ONLY THE YAML FILE IS HELPING IN GETTING HOW MANY        CLASSES OF IMAGES ARE THERE
 
 4 BOTH THE JUPYTER NOTEBOOKS HAVE BEEN UPDATED WITH THE REQUIRED VARIABLES AS WELL AS THE EXAMPLE DELL PATHS FOR WINDOWS. 
 
 5 THE PATH_DATA_ORG REFERS TO THE ALL_DATA PATH  ,   PATH_YAML_FILE REFERS THE YAML FILE PATH ,  PATH_TARG_IMG REFERS TO THE IMAGES FOLDER PRESENT INSIDE THE ALL_DATA FOLDER

 6 THE PATH_TARG_LAB REFERS TO THE LABELS PRESENT INSIDE THE ALL_DATA FOLDER 
 
 7 ACCORDING TO THE FIFTH POINT THE LINK LEADS TO THE ALL_DATA FOLDER
 
 8 COMMENTS AND MARKDOWNS HAVE BEEN ADDED 
 
 9 Yolo Documentation Link [https://docs.ultralytics.com/quickstart/#install-ultralytics]

#### Reference
Please read `Naming Convention` in this `README.md` before you work on any of these folders/files.

1 [Internal Google Drive doc](https://drive.google.com/drive/folders/1TiXdoWbD8aqwayLST151dUWWCACeISXF)

2 [Google Drive Location for Related Work Papers](https://drive.google.com/drive/folders/1wq1z3tUB09EFJdpQrFNbHNOiuqNsdOni)

3 [Related Works Google Sheet](https://docs.google.com/spreadsheets/d/1gyXvzw269Ee8lSSiVrOocGk2bdRN_eWP/edit?usp=drive_web&ouid=104613859561678352384&rtpof=true)

 Update the `Related Works` in this README before updating the sheet. Follow the [rules](https://docs.google.com/document/d/1_kGMcy5ILWHDtI7YqfuFGZl5bnOqi34WHpl1e_GihdE/edit) while filling this sheet.

4 [Results Google Sheet](https://docs.google.com/spreadsheets/d/1EyUZM3Xv9DtaDcqpCOwG8cjCi2KWtWCe/edit?usp=drive_web&ouid=104613859561678352384&rtpof=true)

 [Copied from [Results template](https://docs.google.com/spreadsheets/d/1Oa-86WlDJYPJIiNM48aJDW8wXDMzkrQ9CEZNMdb8gsk/edit#gid=496747564).

5 [Google Drive Folder for Datasets](https://drive.google.com/drive/folders/1oBcpRkJB-ynJfzuPlxb1l7h8MyNVKGIo?usp=drive_link)

6 [Results -> Screenshots](https://drive.google.com/drive/folders/1MrYsLoIQfl8WwhgS_-Y6G6e1L31YH5EG)

#### Supporting Docs
1. [Getting Started in Research / Research Focus](https://docs.google.com/document/d/1dDHKlv6a-7JldrsCaj7PShCilOsZOf7A0bP63i-k1rA/edit)

2. [Research Paper Writing Guidelines](https://docs.google.com/document/d/1vc9HRzuDVTnC2EqWubcr-Lz2rf_9Jowf0ejHJ5aNolc/edit#)

3. [Brainstorming Ideas for Research Paper / Research contribution of a paper](https://docs.google.com/document/d/1j9vxK1BPQK7ZCLWLDQyv7W6oTpTpzbxz63LJHKJZgqA/edit)

4. [Few points for dataset repositories](https://docs.google.com/document/d/10V6Ffyz7RzyoTZsGFp5YqBUqLsUzcl_wpg7irJhUa2A/edit)

5. [Google Doc](https://docs.google.com/document/d/1xzuPzjipXPCVGZEUh0VOo1C2FUvbH7wlPxL6LtIYHjY/edit?pli=1#heading=h.oantbixwun04) for Recommended books/courses for Data Science

#### Potential Dataset

First column named `Dataset` should put the link to the website such as Kaggle where dataset resides. For the third column named `Google Drive Folder`, update the google drive folder link to each of the sub-folders specific to each of the datasets (e.g., `Dataset1_India_food_production`, `Dataset2_Australia_food_production`) in the following table. The sub-folders should be created under the Google Drive folder mentioned in `Reference` (See `5` in `Reference`) as long as it it is in <= 2 GBs size.  If the actual data is huge, then preprocess, extract features, and save this intermediate data (in <= 2 GBs size) in the Google Drive. Your notebooks should read data from the following Google Drive folders in column `Google Drive Folder`.


| Dataset  | Size | Google Drive Folder |Comments |
| ------------- | ------------- | ------------- | ------------- |
|[Dataset 1](https://linktoweb.com) | ~X data points  | [link](https://drive.google.com/drive/folders/1oBcpRkJB-ynJfzuPlxb1l7h8MyNVKGIo?usp=drive_link) | Dataset consists of the two main folder named all_data and internal folders include labels, images, and data.yaml file |
|[Dataset 2](https://linktoweb.com) | ~X data points | [link](https://drive.google.com/drive/folders/1oBcpRkJB-ynJfzuPlxb1l7h8MyNVKGIo?usp=drive_link) | Dataset consists of the two main folder named all_data and internal folders include labels, images, and data.yaml file |

### Notebooks
#### Notebook for Dataset 1 
[Dataset1 - Notebook yolov8](https://github.com/leninworld/garbage-image-classification-2024-srm/blob/main/k-fold-yolov8.ipynb)
#### Notebook for Dataset 2
[Dataset2 - Notebook yolov9](https://github.com/leninworld/garbage-image-classification-2024-srm/blob/main/k-fold-yolov9.ipynb)

 ## Potential Algorithms
Note that these are some of suggestions for baseline algorithms to get started which will be used to be compared with your proposed approach/algorithm. For your proposed algorithm, there can be potentially other approaches that include but are not limited to deep neural networks (Transformers, LSTM, RNN), Graph Theory based approaches, Contextual Graph approaches, Hybrid approaches. You may want to read existing research papers (including all papers published in the last five years related to this topic).
### For Regression based problems where output is a numerical value
- [Linear Regression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html)
- [Support Vector Regressor](https://scikit-learn.org/stable/modules/generated/sklearn.svm.SVR.html)
- [Decision Tree Regressor](https://scikit-learn.org/stable/modules/tree.html#regression)
- [K-Nearest Neighbors (KNN)](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsRegressor.html)
- [XGBoost](https://xgboost.readthedocs.io/en/stable/) | [link](https://machinelearningmastery.com/xgboost-for-regression/)
- [Multi-layer Perceptron](https://scikit-learn.org/stable/modules/generated/sklearn.neural_network.MLPRegressor.html)
### For Classification based problems where predicated label is a categorical value
- [Logistic regression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)
- [Support Vector Machine](https://scikit-learn.org/stable/modules/svm.html)
- [KNN](https://scikit-learn.org/stable/modules/neighbors.html)
- [Naive Bayes](https://scikit-learn.org/stable/modules/naive_bayes.html)
- [Random Forest](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)
- [XGBoost Classifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.GradientBoostingClassifier.html)
- [Multi-layer Perceptron](https://scikit-learn.org/stable/modules/generated/sklearn.neural_network.MLPClassifier.html)
- [Conditional Random Forest (CRF)](https://sklearn-crfsuite.readthedocs.io/en/latest/tutorial.html)
- [Batch Run Top Classifiers all-at-once](https://scikit-learn.org/stable/auto_examples/classification/plot_classifier_comparison.html)

## Evaluation metrics

### Classification based evaluation metrics
- [Accuracy](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.accuracy_score.html)
- [Precision](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.precision_score.html)
- [Recall](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.recall_score.html)
- [F1-score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.f1_score.html)
- [ROC](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.roc_curve.html)
- [AUC](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.auc.html)
- [Confusion matrix](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.confusion_matrix.html)
- [classification report](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.classification_report.html)

### Regression based evaluation metrics
- [Mean absolute error](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.mean_absolute_error.html)
- [Mean square error](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.mean_squared_error.html)
- [RMSE](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.root_mean_squared_error.html)
- [R-Squared](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.r2_score.html)

### Timelines:
(Note: This is a sample possible task added below. You may add or edit as per your need. Please (DD-MMM-YYYY to DD-MMM-YYYY) format for start and end date for each of the milestone)

| Milestone  | Timeline | Contributors |
| ------------- | ------------- | ------------- |
| Data Preprocessing   | (01-March-2024 - 20-March-2024) | Meyyappan , Nandhakishore |
| Researching proposed methods (if any) | (18-March-2024) | Meyyappan , Nandhakishore |
| Related Work Google Sheet update | (18-March-2024) | Meyyappan , Nandhakishore |
| Development and Testing | (21-March-2024 - 01-April-2024) | Meyyappan ,  Nandhakishore |
| Experiments (all methods) | (26-March-2024 - 15-April-2024) | Meyyappan ,  Nandhakishore |
| Results analysis | (15-March-2024 - 20-April-2024) | Meyyappan , Nandhakishore  |
| Latex overleaf writing| (17-April-2024) | Meyyappan , Nandhakishore |

### Sample Code notebooks

[Sample Notebook with code](https://github.com/leninworld/lights_research_notebook_templates)

### Related Works
1 [A Novel Multi-Branch Channel Expansion Network for Garbage Image Classification](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9165751)

2 [Depth-Wise Separable Convolution Attention Module for Garbage Image Classification](https://www.proquest.com/docview/2637842115?accountid=28657&sourcetype=Scholarly%20Journals)

3 [YOLOv5-OCDS: An Improved Garbage Detection Model Based on YOLOv5 ](https://www.mdpi.com/2079-9292/12/16/3403)

4 [Learning fusion feature representation for garbage image classification model in human–robot interaction](https://www.sciencedirect.com/science/article/abs/pii/S1350449522004388)

5 [New Benchmark for Household Garbage Image Recognition](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9737542)

6 [Garbage classification system based on improved ShuffleNet v2](https://drive.google.com/file/d/1kSrKWClVO5UJullSm0NKVAUUJO2L6tS8/view)

7 [An Improved ResNet-50 for Garbage Image Classification](https://hrcak.srce.hr/file/408378)

8 [Campus Garbage Image Classification
Algorithm Based on New Attention
Mechanism](ijeie.jalaxy.com.tw/contents/ijeie-v13-n4/ijeie-2021-v13-n4-p131-141.pdf)

9 [Image Recognition for Garbage Classification Based on Transfer Learning and Model Fusion](https://www.proquest.com/docview/2701962827?pq-origsite=gscholar&fromopenview=true&sourcetype=Scholarly%20Journals)

10 [An Automatic Garbage Classification System
Based on Deep Learning](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9144549)

11 [Automatic Image-Based Waste Classification](http://refbase.cvc.uab.es/files/RSV2019.pdf)

12 [Research on real-time multiple single garbage classification based on convolutional neural network](https://downloads.hindawi.com/journals/mpe/2020/5795976.pdf)

13 [X-DenseNet: Deep Learning for Garbage
Classification Based on Visual Images](https://iopscience.iop.org/article/10.1088/1742-6596/1575/1/012139/pdf)

14 [Fine-Tuning Models Comparisons on Garbage Classification for
Recyclability](https://arxiv.org/ftp/arxiv/papers/1908/1908.04393.pdf)

15 [Clean our city: An automatic urban garbage classification algorithm using computer vision and transfer learning technologies](https://iopscience.iop.org/article/10.1088/1742-6596/1994/1/012022/pdf)

16 [Intelligent garbage classification system based on improve MobileNetV3-Large](https://www.tandfonline.com/doi/pdf/10.1080/09540091.2022.2067127)

17 [Garbage image recognition and classification
based on hog feature and SVM-Boosting](https://iopscience.iop.org/article/10.1088/1742-6596/1966/1/012002/pdf)

18 [A Novel Intelligent Garbage Classification
System Based on Deep Learning and an
Embedded Linux System](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9543664)

19 [Optimization of CNN-based Garbage Classification Model](https://dl.acm.org/doi/pdf/10.1145/3424978.3425089)

20 [Research on Garbage Image Classification Method Based on ResNet-34 Deep Network](http://www.ijamce.com/Papers/IJAMCE20210702.pdf)

21 [Garbage Waste Segregation Using Deep Learning
Technique](https://iopscience.iop.org/article/10.1088/1757-899X/1012/1/012040/pdf)

22 [A Web-Based Dataset for Garbage Classification Based
on Shanghai’s Rule](https://www.ijmlc.org/vol10/979-AM0040.pdf)

23 [Office Garbage Intelligent Classification Based on
Inception-v3 Transfer Learning Model](https://iopscience.iop.org/article/10.1088/1742-6596/1487/1/012008/pdf)

24 [Intelligent garbage classification system based on
improve MobileNetV3-Large](https://www.tandfonline.com/doi/pdf/10.1080/09540091.2022.2067127)

25 [Campus Garbage Image Classification
Algorithm Based on New Attention
Mechanism](http://ijeie.jalaxy.com.tw/contents/ijeie-v13-n4/ijeie-2021-v13-n4-p131-141.pdf)

26 [Image Recognition for Garbage Classification Based on Transfer Learning and Model Fusion](https://www.hindawi.com/journals/mpe/2022/4793555/)

27 [Automatic Image-Based Waste Classification](http://refbase.cvc.uab.es/files/RSV2019.pdf)

Class submissions/others:

[Report from Stanford class](http://cs230.stanford.edu/projects_fall_2021/reports/103171653.pdf)

#### Collaborators

Nandhakishore D

Meyyappan

Surya K

Lenin Mookiah

Bakkia Lakshmi

## Miscellaneous

### Tools for visualization (if any)

- [Code Pen](https://codepen.io/) - Used to build new visulization using d3.js and showcase
- [Plotly- 3D](https://plotly.com/python/)
- [Bokeh](https://demo.bokeh.org/)
- [Altair](https://altair-viz.github.io/gallery/index.html)

### Framework/Tools for Data Science
- [sklearn](https://scikit-learn.org/) library

### Naming convention
- When creating a new folder or notebook use some naming convention such as <Dataset1_Data> <Dataset1_Notebook.ipynb>
- Use `camelCase`

Examples:

   - Dataset1_Notebook_SVMonly.ipynb
   - Dataset1_Notebook_AllOtherModels.ipynb
   - Dataset1_Food_Production
   - Dataset1_Results_Screenshots_SVMonly.ipynb
   - Dataset1_Results_AllOtherModels.ipynb

### Checklist for Contributors

Please check each of the folders in the checklist in `Reference` has been updated such as Dataset folders.

Check if reading from the notebook is from the Dataset folder (5 in `Reference`) shared in this document.

## Additional Links

1. [Data repositories for dataset search - Google Docs](https://docs.google.com/document/d/10V6Ffyz7RzyoTZsGFp5YqBUqLsUzcl_wpg7irJhUa2A/edit)

2. [Python Basics Mini-Projects](https://drive.google.com/drive/folders/1476GpVUCjqG6b2tPr_5gRavgHK5hE8gY) if you want to brush up or freshly learn Python skills quickly

3. [Jenni AI Writing Assistant / / English Correction](https://jenni.ai/)

4. [Chat GPT Writing Assistant / English correction](https://chat.openai.com/)

5. [Google Doc for English Correction](https://support.google.com/docs/answer/57859?hl=en&co=GENIE.Platform%3DDesktop)

6. [Google Doc - Latex Writing](https://docs.google.com/document/d/1Uvf6eaRHl5U2Fb01JFbQEo3Nso-LhUOspBdQWfZgUbI/edit#heading=h.mq7i9vkiua97)

7. [Convert HTML to PDF](https://docs.google.com/document/d/1IEhezceQNwOk2DLbqO1xZs51CZ_bRf-Q0vZ3zoAK6FA/edit)
| [video](https://drive.google.com/file/d/1rIA93OQgzsPWl9ZMZu7IZK3nGvgKKPpv/view?usp=drive_link)

8. [Notebook Checklist](https://docs.google.com/document/d/1iDh04zlQJ6_Dr0i97IVMUcpIi6rxkv5XSFNP4F7rsqI/edit)
