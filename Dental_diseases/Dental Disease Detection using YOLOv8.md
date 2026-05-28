**Dental Disease Detection using YOLOv8**

**Project Overview**

This project focuses on developing an AI-based dental disease detection system using the YOLOv8 object detection model. The model is trained to identify and localize multiple dental conditions from dental images.

**Dataset Description**

The dataset consists of four dental disease categories:

1. Advance Enamel Caries
1. Early-Stage Enamel Caries
1. Gingivitis
1. Tooth Discoloration

Each disease folder contains:

1. Images folder
1. Annotation folder

**Dataset Statistics**

|**Disease Category**|**Total Images**|
| :- | :- |
|Advance Enamel Caries|800|
|Early-Stage Enamel Caries|800|
|Gingivitis|936|
|Tooth Discoloration|1373|

**Total Dataset Size**

1. Total Images: 3909
1. Annotated Images: 3906

**Class Labels**

|**Class ID**|**Disease**|
| :- | :- |
|0|Gingivitis|
|1|Caries|
|2|Tooth Discoloration|

Note:\
Both Advance Enamel Caries and Early-Stage Enamel Caries are grouped under the same class label (Caries).

**Methodology**

**1. Data Collection**

Kaggle

**2. Data Preprocessing**

1. Image standardization
1. Image resizing
1. Annotation verification
1. Removal of missing or invalid annotations

**3. Annotation Conversion**

The annotation files were converted from JSON format to YOLO TXT format.

YOLO format:

class\_id 		x\_center 	y\_center	 width	 	height

All bounding box values were normalized between 0 and 1.

**4. Dataset Splitting**

Each disease class was split separately into:

1. Training Set → 70%
1. Validation Set → 15%
1. Testing Set → 15%

This approach was used to maintain proper class distribution and avoid dataset imbalance issues.






**Final Dataset Structure**

YOLO\_Dental\_Dataset/

1. images/
   1. train/
   1. val/
   1. test/
1. labels/
   1. train/
   1. val/
   1. test/
1. data.yaml

**Model Used**

Selected Model:

- YOLOv8s

Reason:

1. Better balance between speed and accuracy
1. Suitable for medical image object detection
1. Efficient GPU utilization in Google Colab

**Training Configuration**

|**Parameter**|**Value**|
| :- | :- |
|Epochs|50|
|Image Size|640|
|Batch Size|8|
|Framework|Ultralytics YOLOv8|
|Platform|Google Colab GPU|

**Evaluation Metrics**

The model performance is evaluated using:

1. Precision
1. Recall
1. mAP50
1. mAP50-95
1. Box Loss
1. Classification Loss

**Expected Outcome**

The trained model is expected to:

1. Detect dental diseases automatically
1. Localize affected regions accurately
1. Improve AI-assisted dental image analysis

**Results and Predictions:**

**Sample Detection Outputs**

The YOLOv8 model successfully identified and localized multiple dental diseases from the dental image dataset.

![](Aspose.Words.64832611-6667-4b82-8832-b10bbcea9bba.001.png)

![](Aspose.Words.64832611-6667-4b82-8832-b10bbcea9bba.002.png)

![](Aspose.Words.64832611-6667-4b82-8832-b10bbcea9bba.003.png)

![](Aspose.Words.64832611-6667-4b82-8832-b10bbcea9bba.004.png)

![](Aspose.Words.64832611-6667-4b82-8832-b10bbcea9bba.005.png)

![](Aspose.Words.64832611-6667-4b82-8832-b10bbcea9bba.006.png)

![](Aspose.Words.64832611-6667-4b82-8832-b10bbcea9bba.007.png)

![](Aspose.Words.64832611-6667-4b82-8832-b10bbcea9bba.008.png)

**Training batch** 

![](Aspose.Words.64832611-6667-4b82-8832-b10bbcea9bba.009.png)




**Validation batch:**

![](Aspose.Words.64832611-6667-4b82-8832-b10bbcea9bba.010.png)

**Future Improvements**

1. Increase dataset size
1. Apply augmentation techniques
1. Train higher-capacity YOLO models
1. Optimize model performance for deployment

**Conclusion**

This project demonstrates the implementation of an AI-based dental disease detection pipeline using YOLOv8. The workflow includes dataset preparation, annotation conversion, balanced dataset splitting, model training, and evaluation for automated dental disease localization.

