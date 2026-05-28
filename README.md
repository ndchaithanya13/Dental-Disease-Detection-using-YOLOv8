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

<img width="706" height="481" alt="image" src="https://github.com/user-attachments/assets/6e574e4e-610f-40c7-83e1-f3134554833b" />


<img width="676" height="445" alt="image" src="https://github.com/user-attachments/assets/5950c134-5eff-4ed5-a130-3c2363d73813" />


<img width="713" height="473" alt="image" src="https://github.com/user-attachments/assets/4d6b180f-a1df-4db5-adde-66bd7885dbac" />


<img width="739" height="498" alt="image" src="https://github.com/user-attachments/assets/efdfc42a-7b00-494f-8648-89adca6a842d" />


<img width="714" height="531" alt="image" src="https://github.com/user-attachments/assets/1aae99b9-aa25-4efb-a751-453f5ea8c94c" />


<img width="737" height="550" alt="image" src="https://github.com/user-attachments/assets/8bed2e81-db56-49e6-9914-65da4f37666d" />


<img width="725" height="728" alt="image" src="https://github.com/user-attachments/assets/9137d306-6efa-42f6-941c-17f028fbf18b" />


<img width="783" height="390" alt="image" src="https://github.com/user-attachments/assets/cd93984f-9703-460b-980f-3059583f6e14" />


**Training batch** 

<img width="768" height="763" alt="image" src="https://github.com/user-attachments/assets/ad529631-de57-4ca4-885e-ba0864dee611" />


**Validation batch:**

<img width="825" height="443" alt="image" src="https://github.com/user-attachments/assets/6a5f1cf5-6bd3-4e55-8e3d-193f8f72984c" />


**Future Improvements**

1. Increase dataset size
1. Apply augmentation techniques
1. Train higher-capacity YOLO models
1. Optimize model performance for deployment

**Conclusion**

This project demonstrates the implementation of an AI-based dental disease detection pipeline using YOLOv8. The workflow includes dataset preparation, annotation conversion, balanced dataset splitting, model training, and evaluation for automated dental disease localization.


