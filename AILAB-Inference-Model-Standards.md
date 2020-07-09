
Open questions:
1.	Segmentation annotation standard?
2.	Filepath to input images (to series? Study? Image?) For annotations, how do we know which frame / image a bounding box is on?
3.	What is a failure? If there are 4 images in a study and model processes 3/4, is that a failure? How should these be logged vs. didn’t process anything in the study?

The following may be updated with more functionality in the future. 

# Introduction

The following standards detail how a model should be packaged in order to function within ACR’s AILab framework.  The standards are in line with the Integrating the Healthcare Enterprise (IHE) AI Workflow for Imaging (AIW-I) Technical Framework ( https://www.ihe.net/resources/technical_frameworks/#radiology). AILab expects all models to be packaged in a Docker container. 

Mandatory files:
1.	Docker image 
2.	ReadMe.md

# Docker Standards

Evaluating AI models from multiple vendors/developers for the same Touch-AI use case requires automation. AI-Lab uses Docker containers to run the model but requires the following content.
When a user begins an evaluation of a model, AILab will first build the image and then run the container.  The following outlines Docker build and run requirements and suggestions.

1. Provide a Manifest (ReadMe.md) that must contain the following: [Sample ReadMe.md](https://github.com/ACRCode/connect_documentation/blob/master/sample_readme.md)
   1. How to build docker linux command line
      1. Optional: How to build from scratch if there is a GitHub repo associated with the build
      2. Suggested base image: Debian slim
      3. Build-args
         1. Include all in the readme
         2. Suggestion: if you foresee needing to tweak any part of your model, make it a build argument so that the whole container does not need to be updated for a small fix
   2. How to run docker linux command line
      1. Mandatory Run-args – AILab will set and pass these arguments during run
         1. Input data folder: string
         2. Output data folder: string
         3. Scratch folder: string
         4. GPU: integer
         5. Job ID: string
         6. Report url: string
      2. Optional Run-args
         1. Record all other run-args in the readme file – for example the model weights could be a file passed at run time
         2. These must have a default value 
   3. Include the filetype of the model's expected input. Acceptable filetypes are
         1. PNG
         2. DICOM
         3. NIFTI
         4. JPEG
2. Docker build Logging
   1. Write to stdout, stderr
3. Size limitations
   1. Remove any unnecessary packages etc.
   2. Recommend using Debian slim as a base image to keep size down
4. Communication between the Docker container and the service
   1. The container can POST JSON messages back to AILAB service using the report_url run argument provided by the service
   2. Valid key value pairs
      1. Mandatory 
         1. ‘jobId’: return the jobID used as a run argument
      2. Optional
         1. ‘jobStatus’: ‘running’, ‘complete’, ‘failure’
            1. Note: sending jobStatus: failure will trigger the AILAB service to stop the container
         2. ‘jobProgress’: integer 0-100 indicating percentage of job completed
   3. At job completion set the ‘jobStatus’ to complete and post the JSON message to report_url
   4. Example JSONS
      1. Progress update message
         1. {'jobId':args.job_id, ‘jobStatus’:’running’, ‘jobProgress’:5}
      2. Job complete message
         1. {'jobId':args.job_id, ‘jobStatus’:’complete’}

# Inference Model Standards

Once the container is running, the following outlines input and output formats, and run requirements. 

1. Logging
   1. The build logs should be different from the running container’s logs.
   2. Create a log file where errors are logged in the output data folder
      1. Unique name = modelname_timestamp.log
   3. When writing to the log file, always log timestamp, image filepath, type of error
   4. Continue running if error is not fatal
2. Data input
   1. All files will be located in the input data folder
   2. The input data folder will have a CSV file with filepaths to studies
      1. ‘input.csv’
      2. AILAB will take care of choosing which series/images to send as input
      3. All data in the input folder will match the filetype of expected input indicated in the readme.me
      4. Each study will have a unique StudyInstanceUID. However, there may be multiple rows in the CSV if a study has more than one file associated with it. 
      5. CSV format
         1. Row 1: headers with column names
         2. Column 1: ‘StudyInstanceUID’
         3. Column 2: ‘filepath’ (to series? Study? Image? Frame?)
3. Data preprocessing
   1. Models can expect Connect will handle the following data validation and cleansing steps
      1. Filter studies by body part, exam type, filetype etc.
      2. Image filetype transformations
         1. Basic filetype transformations, AILAB does not guarantee a standard size or shape for any filetype
         2. E.g. Dicom SR --> NIFTI
         3. E.g. DICOM --> PNG
      3. Dataset validation
         1. Checks filetype among all data
         2. Check for missing / invalid annotations
         3. Series / image selection
      4. Deidentification (if necessary)
      5. Splitting dataset into batches and compiling results (for storage purposes)
   2. Any other data transformations (like the ones listed below) must be handled within the container
      1. Resizing, compressing
      2. Normalization
      3. Flipping, rotating, scaling
      4. Filtering / feature extraction
   3. While AILab will handle data validation and cleansing, we expect the data will not be perfectly formatted at every facility. We strongly recommend using try catch statements during data preprocessing to prevent one weird data point from crashing the entire container.
      1. Log count of studies successfully processed and count of failures with filepaths and types of errors
   4. Transforming data
      1. Save any temporary data to scratch folder
         1. E.g. numpy objects, processed pngs, tenserflow tensors, jsons etc.
      2. Transformed data will not persist once inference is finished
4. Model weights
   1. Recommendation: The model weights can be an input to the container so that it’s easier to update and train in the future without having to update the docker
      1. H7 file, pt file etc.
5. Data Output
   1. Return raw predictions as JSONs and ACR will run the evaluation metrics
      1. ACR will provide a sample JSON specific to the use case
      2. See JSON structure for more detailed information
   2. Classification element
      1. Return a probability distribution across classes
      2. JSON example
         1. { "name" : "pneumonia_classification"
        "output" : { "0" : 0, "1", 0.3, "2" : 0.7 }}
         2. { "name" : "breast_density_classification"
        "output" : { "1" : 0, "2", 0.3, "3" : 0.6, “4”: 0.1 }}
   3. Continuous element
      1. Return a floating point
      2. JSON example
         1. { "name" : "pxs_score"
        "output" : { 7.4 }}
   4. Segmentation element
      1. Return a DICOM table in JSON format
         1. If there are multiple instances / frames in a study, how do we indicate which one the segmentation is on?
      2. JSON example
         1.	
   5. Bounding Box element
      1. Return a Bounding box: (top_left_hand_corner, bottom_right_hand_corner) two points to define rectangle  This should be represented in JSON as defined in DICOM supplement 219 ftp://medical.nema.org/medical/dicom/supps/Frozen/sup219_fz_JSONSR.pdf
         1. each point is defined as 2 coordinates (x,y) where x is the first dimension corresponds to the horizontal offset, y is the second dimension corresponds to the vertical offset
         2. For reference:  http://dicom.nema.org/medical/Dicom/2016a/output/chtml/part03/sect_C.10.5.html#sect_C.10.5.1.2
      2. JSON example
         1. {"pneumonia_bounding_boxes": {"pneumonia_bounding_box_1":"{"top_left_hand_corner": {"x":3, "y":3}, "bottom_right_hand_corner":{"x":7, "y":7}}}}
6. How to access the gpu 
   1. Models can expect that a GPU will be available to run but it is optional for the model to actually utilize the GPU
   2. Models must use the latest version of CUDA to access the gpu
      1. If not, then the developers must provide the docker build from scratch in the documentation

# Model Evaluation

After the container returns the output JSON, the following outlines how AILAB will evaluate the model’s performance on the input data set. 
See model evaluation standards document

https://acrconfluence.acr.org/pages/viewpage.action?spaceKey=MOON&title=Algorithm+Evaluation+Standards



 
### Appendix
1.	JSON format
https://acrconfluence.acr.org/display/MOON/Model+Output+JSON
2.	Sample ReadMe.md
apiVersion: core.oam.dev/v1alpha2
kind: Component
metadata:
  name: example-aimodel-server
spec:
  workload:
    apiVersion: core.oam.dev/v1alpha2
    kind: Server
    spec:
      osType: linux
      containers:
      - name: my-aimodel-server
        image: example/my-aimodel-server@sha256:72e996751fe42b2a0c1e6355730dc2751ccda50564fec929f76804a6365ef5ef
        inputFiletype: DICOM
        resources:
          cpu:
            required: 1.0
          memory:
            required: 100MB
          gpu:
            required: 1.0
          volume:
          - name: "inputVolume"
            mountPath: run argument
            accessMode: RO
            sharingPolicy: Shared
          - name: "ouputVolume"
            mountPath: run argument
            accessMode: RW
            sharingPolicy: Shared
          - name: "scratchVolume"
            mountPath: run argument
            accessMode: RW
            sharingPolicy: Shared
        ports:
        - name: http
          value: 8080
        livenessProbe:
          httpGet:
            port: 8080
            path: /healthz
        readinessProbe:
          httpGet:
            port: 8080
            path: /healthz
        parameters:
          - name: "gpu"
            type: number
            defaultValue: 0
          - name: "reportUrl"
            type: string
            defaultValue: “http://foo.bar”
          - name: "jobId"
            type: string
            defaultValue: “job0”
          - name: "modelFilepath"
            type: string
            defaultValue: “model.pt”

3.	Data preprocessing
Data Cleansing and Validation by AILab	Data Transformation by Model
i.	Filter studies by body part, exam type, filetype etc.
ii.	Image filetype transformations
1.	Dicom SR --> NIFTI
2.	DICOM --> PNG
iii.	Dataset validation
3.	Checks filetype among all data
4.	Check for missing / invalid annotations
5.	Series / image selection
iv.	Anonymization
6.	On cloud 
v.	Splitting dataset into batches and compiling results (for storage purposes)	vi.	Resizing, compressing
vii.	Normalization
viii.	Flipping, rotating, scaling
ix.	Filtering (MGH filtered out breast implant studies) / feature extraction
x.	Anything else

