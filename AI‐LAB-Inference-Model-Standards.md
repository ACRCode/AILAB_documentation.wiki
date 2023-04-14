The following may be updated with more functionality over time. 

# Introduction

The following standards detail how a model should be packaged in order to function within ACR’s AI-LAB framework for inference and evaluation.  The standards are in line with the [Integrating the Healthcare Enterprise (IHE) AI Workflow for Imaging (AIW-I) Technical Framework](https://www.ihe.net/resources/technical_frameworks/#radiology). AI-LAB expects all models to be packaged in a Docker container. 

Mandatory files:
1.	Dockerfile
2.	ReadMe.txt

# Docker Standards

Evaluating AI models from multiple vendors/developers for the same Touch-AI use case requires automation. AI-LAB uses Docker containers to run the model and requires the following standards.
When a user begins an evaluation of a model, AI-LAB will first build the image and then run the container.  The following outlines Docker build and run requirements along with best practices.  Additionally, the model manifest is in line with the [Open Application Model Specifications](https://oam.dev/).
1. Package versions
   1. Within the Docker file, specify the version(s) for each package.
2. Provide a Manifest (ReadMe.txt) that must contain the following: [Sample ReadMe.txt](https://github.com/ACRCode/AILAB_documentation/blob/master/sample_readme.txt)
   1. How to build docker linux command line
      1. Optional: How to build from scratch if there is a GitHub repo associated with the build
      2. Suggested base image: Debian slim
      3. Build-args
         1. Include all in the readme
         2. Suggestion: if you foresee needing to tweak any part of your model, make it a build argument so that the whole container does not need to be updated for a small fix
   2. How to run docker linux command line
      1. Mandatory Run-args – AI-LAB will set and pass these arguments during run
         1. GPU: integer or `None`
            1. GPU is a mandatory Run-arg even if the container does not utilize a GPU.
            2. `None` indicates that there is no GPU available.
         2. Job ID: string
         3. Report url: string
            1. Note: The report url argument is only a mandatory run-arg for on-premise models. Cloud models will not have a report url argument.
         4. S3: string
            1. Note: The s3 argument is only a mandatory run-arg for cloud models. On-premise models will not have an s3 argument. 
      2. Optional Run-args
         1. Record all other run-args in the readme file – for example the model weights could be a file passed at run time
         2. These must have a default value 
      3. Mandatory volume mounts
         1. Input data folder: RO
         2. Output data folder: RW
         3. Scratch folder: RW
   3. Include the filetype of the model's expected input. Acceptable filetypes are
         1. DICOM
            1. Note: AI-LAB currently requires that for any use case involving pixel level predictions, bounding boxes, segmentations for example, the models may only accept DICOM file types as inputs. AI-LAB does not support PNGs or JPEGs for pixel level predictions.
         2. PNG
         3. JPEG
   4. Include optional information for the evaluation metrics calculation
         1. Optional: Two-class classification element threshold
            1. Default value is 0.5
            2. Specify within the container metadata in the readme. Use the element `key`+`Threshold` as the field.
            3. Indicate a number between 0 and 1 that will serve as the threshold for the positive class. If probability of positive class is greater than or equal to the threshold, then classify as positive class. Else, classify as negative class.
         2. Additional optional fields will be added as needed.
3. Docker build Logging
   1. Write to stdout, stderr
4. Size limitations
   1. Remove any unnecessary packages etc.
   2. Recommend using Debian slim as a base image to keep size down

5. Communication between the on-premise Docker container and the service (does not apply to cloud models)
   1. The container can POST JSON messages back to AI-LAB service using the report_url run argument provided by the service.
   2. If the reportUrl provided is either unreachable or returning a non-200 status, the container should continue. AI-LAB will stop the container if there are any problems.
   3. At job completion set the ‘jobStatus’ to complete and post the JSON message to report_url
   4. Example JSONS
      1. Progress update message
         1. `{'jobId':args.job_id, ‘jobStatus’:’running’, ‘jobProgress’:5}`
      2. Job complete message
         1. `{'jobId':args.job_id, ‘jobStatus’:’complete’}`
   5. Valid key value pairs

| Key  | Description |
| ------------- | ------------- |
| `jobId` | Mandatory, return the jobID passed as an argument |
| `jobStatus` | Optional, valid values <ul><li>`running` triggers AI-LAB service to continue to wait</li><li>`complete` triggers AI-LAB service to copy the contents of the output folder and stop the container</li><li>`failure` triggers AI-LAB service to stop the container</li></ul>  |
| `jobProgress` | Optional, integer 0-100 indicating percentage of job completed |


    
# On-Premise Inference Model Standards

Once the container is running, the following outlines input and output formats, and run requirements. 

1. Logging
   1. The build logs should be different from the running container’s logs.
   2. All container runtime output should be captured and stored in `{OUTPUT_VOLUME}/modelname_timestamp.log` file. You can redirect stderr and stdout.
   3. When writing to the log file, always log timestamp, image filepath, type of error
   4. Continue running if error is not fatal
2. Data input
   1. All files will be mounted to the input data folder.
   2. The input data folder will have a CSV file with filepaths to studies. The filepaths are absolute that reference folders on the volume mount.
      1. `{INPUT_VOLUME}/input.csv`
      2. AI-LAB will take care of choosing which series/images to send as input.
      3. All data in the input folder will match the filetype of expected input indicated in the readme.txt.
      4. Each study will have a unique StudyInstanceUID. However, there may be multiple rows in the CSV if a study has more than one file associated with it. 
      5. CSV format
         1. Row 1: headers with column names
         2. Column 1: `studyInstanceUID`
         3. Column 2: `filepath` (to instance level)

3. Data preprocessing
   1. Models can expect Connect will handle certain data cleansing and validation processes but other data preprocessing must be handled within the container.

| Data Cleansing and Validation by AI-LAB  | Data Transformation by Model |
| ------------- | ------------- |
| Filtering studies by body part, exam type, filetype etc. | Resizing, compressing |
| Image filetype transformations <ul><li>E.g. Dicom SR → DICOM</li><li>E.g.DICOM → PNG</li></ul> | Normalization  |
| Dataset validation <ul><li>Check filetype among all data</li><li>Check for missing or invalid annotations</li><li>Select relevant series or images</li></ul> | Flipping, rotating, scaling |
| Anonymization  | Additional filtering, feature extraction  |
| Splitting dataset into batches and compiling results (for storage purposes)  | Anything else |

   2. While AI-LAB will handle data validation and cleansing, we expect the data will not be perfectly formatted at every facility. We strongly recommend using try catch statements during data preprocessing to prevent one weird data point from crashing the entire container.
      1. Log count of studies successfully processed and count of failures with filepaths and types of errors
   4. Transforming data
      1. Save any temporary data to scratch folder
         1. E.g. numpy objects, processed pngs, tenserflow tensors, jsons etc.
      2. Transformed data will not persist once inference is finished
4. Model weights
   1. Recommendation: The model weights can be an input to the container so that it’s easier to update and train in the future without having to update the docker
      1. H7 file, pt file etc.
5. Data Output
   1. Return raw predictions as JSONs and AI-LAB will run the evaluation metrics. See the [AI-LAB Output JSON Standards](https://github.com/ACRCode/connect_documentation/wiki/AILAB-Output-JSON-Standards).
6. How to access the GPU
   1. There may be a GPU available to utilize but it is optional for the model to actually use the GPU.
      1. If a GPU is available, then the GPU run argument will be set to an integer indicating which GPU to use.
   2. Models must use the latest version of CUDA to access the GPU.
      1. If not, then the developers must provide the docker build from scratch in the documentation.

# Cloud Inference Model Standards

Once the container is running, the following outlines input and output formats, and run requirements. 

1. Instead of reading and writing to volumes, cloud models will read and write to an S3 Bucket
   1. The path to the s3 bucket will be passed during runtime as an argument (--bucket)
   2. Use the package boto3 to connect to the s3 bucket
   3. Folder structure
      1. Input Directory is `jobs/{jobId}/input/`
         1. Within the bucket, all of the input files and input.csv will be in `jobs/{jobId}/input/`
         2. Within the bucket, the path to the input.csv is `jobs/{jobId}/input/input.csv`
            1. Each study will have a unique StudyInstanceUID. However, there may be multiple rows in the CSV if a study has more than one file associated with it. 
            2. The filepaths are absolute
            3. CSV format
               1. Row 1: headers with column names
               2. Column 1: `studyInstanceUID`
               3. Column 2: `filepath` (to instance level)
      2. Scratch Directory is `jobs/{jobId}/scratch/`
         1. Save any temporary data to scratch folder
            1. E.g. numpy objects, processed pngs, tenserflow tensors, jsons etc.
         2. Transformed data will not persist once inference is finished
      3. Output Directory is `jobs/{jobId}/output/`
         1. All container runtime output should be captured and stored in `jobs/{jobId}/output/modelname_timestamp.log` file. You can redirect stderr and stdout.
         2. Return raw predictions as JSONs and AI-LAB will run the evaluation metrics. See the [AI-LAB Output JSON Standards](https://github.com/ACRCode/connect_documentation/wiki/AILAB-Output-JSON-Standards).
            1. Once the inference is finished, save the predictions to the s3 bucket at `jobs/{jobId}/output/output.json`
               1. Note: Do not write the output.json file until the inference is finished. To write as you go, write the output.json file in the scratch directory and then move to the output directory when finished. 

1. Logging
   1. The build logs should be different from the running container’s logs.
   2. All container runtime output should be captured and stored in `{OUTPUT_VOLUME}/modelname_timestamp.log` file. You can redirect stderr and stdout.
   3. When writing to the log file, always log timestamp, image filepath, type of error
   4. Continue running if error is not fatal
2. Data input
   1. All files will be mounted to the input data folder.
   2. The input data folder will have a CSV file with filepaths to studies. The filepaths are absolute that reference folders on the volume mount.
      1. `{INPUT_VOLUME}/input.csv`
      2. AI-LAB will take care of choosing which series/images to send as input.
      3. All data in the input folder will match the filetype of expected input indicated in the readme.txt.
      4. Each study will have a unique StudyInstanceUID. However, there may be multiple rows in the CSV if a study has more than one file associated with it. 
      5. CSV format
         1. Row 1: headers with column names
         2. Column 1: `studyInstanceUID`
         3. Column 2: `filepath` (to instance level)

3. Data preprocessing
   1. Models can expect Connect will handle certain data cleansing and validation processes but other data preprocessing must be handled within the container.

| Data Cleansing and Validation by AI-LAB  | Data Transformation by Model |
| ------------- | ------------- |
| Filtering studies by body part, exam type, filetype etc. | Resizing, compressing |
| Image filetype transformations <ul><li>E.g. Dicom SR → DICOM</li><li>E.g.DICOM → PNG</li></ul> | Normalization  |
| Dataset validation <ul><li>Check filetype among all data</li><li>Check for missing or invalid annotations</li><li>Select relevant series or images</li></ul> | Flipping, rotating, scaling |
| Anonymization  | Additional filtering, feature extraction  |
| Splitting dataset into batches and compiling results (for storage purposes)  | Anything else |

   2. While AI-LAB will handle data validation and cleansing, we expect the data will not be perfectly formatted at every facility. We strongly recommend using try catch statements during data preprocessing to prevent one weird data point from crashing the entire container.
      1. Log count of studies successfully processed and count of failures with filepaths and types of errors
   4. Transforming data
      1. Save any temporary data to scratch folder
         1. E.g. numpy objects, processed pngs, tenserflow tensors, jsons etc.
      2. Transformed data will not persist once inference is finished
4. Model weights
   1. Recommendation: The model weights can be an input to the container so that it’s easier to update and train in the future without having to update the docker
      1. H7 file, pt file etc.
5. Data Output
   1. Return raw predictions as JSONs and AI-LAB will run the evaluation metrics. See the [AI-LAB Output JSON Standards](https://github.com/ACRCode/connect_documentation/wiki/AILAB-Output-JSON-Standards).
6. How to access the GPU
   1. There may be a GPU available to utilize but it is optional for the model to actually use the GPU.
      1. If a GPU is available, then the GPU run argument will be set to an integer indicating which GPU to use.
   2. Models must use the latest version of CUDA to access the GPU.
      1. If not, then the developers must provide the docker build from scratch in the documentation.

# Model Evaluation

After the container returns the output JSON, AI-LAB will evaluate the model’s performance on the data set by following the standards outlined in [AI-LAB Evaluation Standards](https://github.com/ACRCode/connect_documentation/wiki/AILAB-Evaluation-Standards). 


## Sample Implementation

See the [random classifier model](https://github.com/ACRCode/AILAB_documentation/tree/master/random_classifier) for a simple implementation of the standards.


