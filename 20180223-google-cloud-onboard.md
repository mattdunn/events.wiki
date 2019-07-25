# Google Cloud OnBoard 2018

## Schedule

[Event Schedule](https://cloudplatformonline.com/2018-onboard-anz.html)


## 10:00 AM	- Welcome and Building What’s Next with Google Cloud

- What is serverless story? Cloud Functions
- Pozible (melbourne-based) are using Kubernetes

## 10:40 AM	- Module 1 - Introducing Google Cloud Platform

- [Google Data Center 360 Tour](https://www.youtube.com/watch?v=zDAYZU4A3w0)
- Machine Learning and Big Data differentiator for platform
- Purpose built hardware eg. TPU (Tensor Processing Unit)

## 11:20 AM	- Module 2 - Getting Started with Google Cloud Platform

- Identity platform is separate from GCP
  - Has hierarchy (org-level is root, groups, roles etc)
  - Service accounts
  - Seems similar to unix security model
- In-browser shell is nice
- [Forseti Security](https://forsetisecurity.org)

## 01:00 PM	- Module 3 - Virtual Machines in the Cloud

- VPCs are global
- Subnets span regions
- Disk is encrypted by default; can also provide own encryption key
- Interconnect: Carrier Interconnect, Direct Peering, CDN Interconnect

## 01:40 PM	- Module 4 - Storage in the Cloud

- Buckets are multi-regional by default, but can be regional (and nearline and coldline options too)
- Signed urls for bucket contents are possible e.g. time-limited access
- Bigtable: used by gmail and google analytics
- SQL: Support for automatic storage increases
  - Storage capacity limit of 500GB (modifiable?)
- Spanner: [Quizlet Tests Cloud Spanner](https://quizlet.com/blog/quizlet-cloud-spanner)

## 02:30 PM	- Module 5 - Containers in the Cloud

- Kubernetes: Up and running book
- Google Cloud Container Builder

## 03:30 PM	- Module 6 - Applications in the Cloud

- App Engine: Standard and Flexible
- App Engine Standard: Constraints: Third Party software installs limited
- App Engine Flexible: Containers
- Cloud Functions
  - only node js?
  - deploy directly from source control, don't need to upload
- Cloud Endpoints == API Gateway
  - Supports JWTs, Google API Tokens, Auth0 etc
  - Apigee Edge acquired by Google

## 04:00 PM	- Module 7 - Developing, Deploying, and Monitoring in the Cloud

- Cloud Deployment Manager is equivalent of AWS Cloud Formation
- StackDriver: Monitoring, logging, error reporting, tracing
- Coursera Google SRE course

## 04:30 PM	- Module 8 - Big Data and Machine Learning in the Cloud

- Big Data
  - Dataproc: Managed Hadoop
  - Dataflow: Managed data pipelines, batch and streaming options
  - Dataprep: Visually cleanse data
  - Pub/Sub: Integrates with dataflow
  - Datalab: Jupyter notebooks
- Machine Learning
  - Use googles models or train your own
  - AutoML: Vision
  - Dialogflow API (formerly API.AI): chatbots


## 05:00 PM	- Closing Session | Continue learning with Google Cloud


