The following may be updated with more functionality over time.

# AI-LAB Model Output JSON Standards

   1. Models should return raw predictions as JSONs and AI-LAB will run the evaluation metrics
      1. AI-LAB defines an output JSON structure for models to structure their predictions, [AI-LAB Model Output JSON Structure](https://github.com/ACRCode/connect_documentation/blob/master/model_output.json).
      2. AI-LAB will provide a sample JSON specific to the use case
         1. [Sample pneumonia detection JSON](https://github.com/ACRCode/connect_documentation/blob/master/sample_pneumonia_detection_output.json)
   2. AI-LAB supports the following types of prediction elements:
      1. Classification element
      2. Continuous element
      3. Bounding Box element
      4. Segmentation element


### JSON Key Value Pairs

| Element | Type | Description and Valid Values|
| ------------- | ------------- | ------------- |
| `usecase` | string |Mandatory, provided by AI-LAB |
| `modelName` | string |Mandatory, uniquely identifies the model and the model name will be displayed to the user |
| `studies` | string | Mandatory, beginning of studies list |

studies group

| Element | Type | Description and Valid Values|
| ------------- | ------------- | ------------- |
| `studyInstanceUID` | string | Mandatory, provided by AI-LAB in 'input.csv' |
| `classificationOutput` | string |Optional, beginning of classification predictions for specified study Instance UID |
| `continuousOutput` | string | Optional, beginning of continuous predictions for given study Instance UID|
| `boundingBoxOutput` | string | Optional, beginning of bounding box predictions for given study Instance UID|
| `segmentationOutput` | string | Optional, beginning of segmentation predictions for given study Instance UID|


classificationOutput group

| Element | Type | Description and Valid Values|
| ------------- | ------------- | ------------- |
| `key` | string | Mandatory, provided by AI-LAB in sample JSON |
| `seriesInstanceUID` | number | Optional, identifies the series within the study to which the reference applies. If absent, the annotation will be applied to all series.|
| `sopInstanceUID` | string | Optional, identifies the instance within the series to which the reference applies. If absent, the annotation will be applied to all instances.|
| `output` | string | Optional, beginning of classification predictions for specified key |
| Key class value (for example, `present`) | number | Optional, return a number between 0 and 1 indicating the probability of the study being in this class. Repeat for each Key class value. If the sum of all Key class values for the specified classification key does not sum to 1, AI-LAB will normalize the values until the sum is exactly 1.|

continuousOutput group

| Element | Type | Description and Valid Values|
| ------------- | ------------- | ------------- |
| `key` | string | Mandatory, provided by AI-LAB in sample JSON |
| `seriesInstanceUID` | number | Optional, identifies the series within the study to which the reference applies. If absent, the annotation will be applied to all series.|
| `sopInstanceUID` | string | Optional, identifies the instance within the series to which the reference applies. If absent, the annotation will be applied to all instances.|
| `output` | number | Optional, return a number indicating the prediction for the specified continuous key |


boundingBoxOutput group

| Element | Type | Description and Valid Values|
| ------------- | ------------- | ------------- |
| `key` | string | Mandatory, provided by AI-LAB in sample JSON |
| `seriesInstanceUID` | number | Optional, identifies the series within the study to which the reference applies. If absent, the annotation will be applied to all series.|
| `sopInstanceUID` | string | Optional, identifies the instance within the series to which the reference applies. If absent, the annotation will be applied to all instances.|
| `output` | string | Optional, beginning of bounding box predictions for specified key and frame if present. The box is a rectangle defined by two points, top left hand corner and bottom right hand corner.  See [DICOM Information Object Definitions](http://dicom.nema.org/medical/Dicom/2016a/output/chtml/part03/sect_C.10.5.html#sect_C.10.5.1.2) for more information regarding the coordinate standards.|
| `topLeftHandCorner` | string | Optional, define the x and y coordinates for the top left hand corner of the box. |
| `bottomRightHandCorner` | string | Optional, define the x and y coordinates for the bottom right hand corner of the box. The coordinate values must be greater than or equal to the coordinate values of the `topLeftHandCorner`.|
| `x` | number | Optional, corresponds to the horizontal offset. The value must be less than or equal to the width of the original image.|
| `y` | number | Optional, corresponds to the vertical offset. The value must be less than or equal to the height of the original image.|


segmentationOutput group

| Element | Type | Description and Valid Values|
| ------------- | ------------- | ------------- |
| `key` | string | Mandatory, provided by AI-LAB in sample JSON |
| `seriesInstanceUID` | number | Optional, identifies the series within the study to which the reference applies. If absent, the annotation will be applied to all series.|
| `sopInstanceUID` | string | Optional, identifies the instance within the series to which the reference applies. If absent, the annotation will be applied to all instances.|
| `segmentNumber` | number | Optional, identifies the segment number to which the prediction applies. Required if there are multiple segmentation predictions for the same studyInstanceUID. The first segment is segment number 1 and segment numbers should increase monotonically. |
| `output` | string | Optional, return a table with the same shape as the original image. Each element in the table is a number and represents the segmentation for the corresponding pixel. See [DICOM Information Object Definitions](http://dicom.nema.org/medical/Dicom/2016a/output/chtml/part03/sect_C.10.5.html#sect_C.10.5.1.2) for more information regarding the coordinate standards.|

