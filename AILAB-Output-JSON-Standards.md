The following may be updated with more functionality over time.

# AI-LAB Model Output JSON Standards

   1. Models should return raw predictions as JSONs and AI-LAB will run the evaluation metrics
      1. The JSON should be saved as `{OUTPUT_VOLUME}/output.json`
      2. AI-LAB will provide a sample JSON specific to the use case with defined values for `acrUsecase` and element `key`.
         1. [Sample pneumonia detection JSON](https://github.com/ACRCode/connect_documentation/blob/master/sample_pneumonia_detection_output.json)
   2. All studies will be shown to the user in one of three categories; success, failure, and unknown.
      1. Success
         1. Anything that is not a failure or an unknown is treated as a success. 
         2. The predictions will be processed according to the [AI-LAB Evaluation Standards](https://github.com/ACRCode/AILAB_documentation/wiki/AILAB-Evaluation-Standards) which will be displayed to the user. The user will also have access to the raw predictions.
      2. Failure
         1. If there is a `studyInstanceUID` in the `input.csv` that is not in the `output.json`, this is treated as a failure.  Currently, failures are at the study level.
         2. Users will see a count of failures and the failed `studyInstanceUID`. Users will be pointed to the log files for more information on failures.
         3. A typical reason for a failure could be an error thrown during the preprocessing of the study. For example, expected AP view and not PA view.
         4. If the `output.json` is not structured properly for a particular `studyInstanceUID`, this will also be treated as a failure.
      3. Unknown
         1. If the `output`=`NULL`, this is treated as an unknown. Unknowns are at the level of the element. 
         2. Users will see a count of unknowns by element and the `studyInstanceUID`. Users will be pointed to the log files for more information on unknowns.
         3. For a particular `studyInstanceUID`, there can be many successful prediction elements and there can be many unknown prediction elements. 
         4. A typical reason for an unknown could be a confidence level that is not above a threshold set by the model developer. For example, the model is 51% confident that pneumonia is present but the developer has set 70% to be the minimum threshold for present and 30% to be the maximum threshold for absent and therefore, reports unknown for that particular study.
   3. Prediction data elements
         1. AI-LAB supports the following types of prediction elements:
              1. Classification element
              2. Continuous element
              3. Bounding Box element
              4. Segmentation element
         2. Each data element is defined at either the study, series, instance, or frame level. All pixel-level data elements, like bounding boxes and segmentations, are at the instance or frame level.
         3. Some data elements should have only one prediction per object. For example, breast density classification is defined at the study level and therefore, there should be only one prediction returned per study. If the model returns multiple predictions for the same object when there is meant to only be one, AI-LAB will use the first prediction for the metrics calculations. Other data elements can have multiple predictions per object. For example, there can be multiple pneumonia bounding boxes returned for the same instance.

### JSON Key Value Pairs

| Element | Type | Description and Valid Values|
| ------------- | ------------- | ------------- |
| `usecase` | string |Mandatory, provided by AI-LAB |
| `modelName` | string |Mandatory, uniquely identifies the model and the model name will be displayed to the user |
| `studies` | array | Mandatory, beginning of studies list |

studies group

| Element | Type | Description and Valid Values|
| ------------- | ------------- | ------------- |
| `studyInstanceUID` | string | Mandatory, provided by AI-LAB in 'input.csv' |
| `classificationOutput` | array |Optional, beginning of classification predictions for specified study Instance UID |
| `continuousOutput` | array | Optional, beginning of continuous predictions for given study Instance UID|
| `boundingBoxOutput` | array | Optional, beginning of bounding box predictions for given study Instance UID|
| `segmentationOutput` | array | Optional, beginning of segmentation predictions for given study Instance UID|


classificationOutput group

| Element | Type | Description and Valid Values|
| ------------- | ------------- | ------------- |
| `key` | string | Mandatory, provided by AI-LAB in sample JSON |
| `seriesInstanceUID` | string | Optional, identifies the series within the study to which the reference applies. If absent, the annotation will be applied to all series. Required if the annotation is at the instance level.|
| `sopInstanceUID` | string | Optional, identifies the instance within the series to which the reference applies. If absent, the annotation will be applied to all instances.|
| `output` | object | Optional, beginning of classification predictions for specified key. Set to `NULL` to indicate unknown. |
| Key class value (for example, `present`) | number | Optional, return a number between 0 and 1 indicating the probability of the study being in this class. Repeat for each Key class value.|

continuousOutput group

| Element | Type | Description and Valid Values|
| ------------- | ------------- | ------------- |
| `key` | string | Mandatory, provided by AI-LAB in sample JSON |
| `seriesInstanceUID` | string | Optional, identifies the series within the study to which the reference applies. If absent, the annotation will be applied to all series. Required if the annotation is at the instance level.|
| `sopInstanceUID` | string | Optional, identifies the instance within the series to which the reference applies. If absent, the annotation will be applied to all instances.|
| `output` | number | Optional, return a number indicating the prediction for the specified continuous key. Set to `NULL` to indicate unknown. |


boundingBoxOutput group

| Element | Type | Description and Valid Values|
| ------------- | ------------- | ------------- |
| `key` | string | Mandatory, provided by AI-LAB in sample JSON |
| `seriesInstanceUID` | string | Optional, identifies the series within the study to which the reference applies. If absent, the annotation will be applied to all series. Required if the annotation is at the instance level.|
| `sopInstanceUID` | string | Optional, identifies the instance within the series to which the reference applies. If absent, the annotation will be applied to all instances.|
| `output` | object | Optional, beginning of bounding box predictions for specified key and frame if present. The box is a rectangle defined by two points, top left hand corner and bottom right hand corner.  See [DICOM Information Object Definitions](http://dicom.nema.org/medical/Dicom/2016a/output/chtml/part03/sect_C.10.5.html#sect_C.10.5.1.2) for more information regarding the coordinate standards. Set to `NULL` to indicate unknown.|
| `topLeftHandCorner` | object | Optional, define the x and y coordinates for the top left hand corner of the box. |
| `bottomRightHandCorner` | object | Optional, define the x and y coordinates for the bottom right hand corner of the box. The coordinate values must be greater than or equal to the coordinate values of the `topLeftHandCorner`.|
| `x` | number | Optional, corresponds to the horizontal offset. The value must be less than or equal to the width of the original image.|
| `y` | number | Optional, corresponds to the vertical offset. The value must be less than or equal to the height of the original image.|


segmentationOutput group

| Element | Type | Description and Valid Values|
| ------------- | ------------- | ------------- |
| `key` | string | Mandatory, provided by AI-LAB in sample JSON |
| `seriesInstanceUID` | string | Optional, identifies the series within the study to which the reference applies. If absent, the annotation will be applied to all series. Required if the annotation is at the instance level.|
| `sopInstanceUID` | string | Optional, identifies the instance within the series to which the reference applies. If absent, the annotation will be applied to all instances.|
| `segmentNumber` | number | Optional, identifies the segment number to which the prediction applies. Required if there are multiple segmentation predictions for the same studyInstanceUID. The first segment is segment number 1 and segment numbers should increase monotonically. |
| `output` | array | Optional, return a table with the same shape as the original image. Each value in the table is a 0 or 1 and represents the segmentation for the corresponding pixel. See [DICOM Information Object Definitions](http://dicom.nema.org/medical/Dicom/2016a/output/chtml/part03/sect_C.10.5.html#sect_C.10.5.1.2) for more information regarding the coordinate standards. Set to `NULL` to indicate unknown.|

