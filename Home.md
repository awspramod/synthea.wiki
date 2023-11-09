# Running Synthea<sup>TM</sup> on AWS

Amazon Elastic Compute Cloud (Amazon EC2) is a versatile computing platform that offers over 700 different instances and allows you to choose the latest processors, storage options, networking configurations, operating systems, and payment plans that best suit your needs. When you use an Amazon Machine Image (AMI), it helps you set up EC2 faster with pre-configured settings and software.

CloudFormation is a tool that automates deployments, making it easier to set up the necessary resources and install any prerequisites, like Amazon Corretto (a free, cross-platform, production-ready version of OpenJDK). When you pair this with Amazon S3 storage, you can store large amounts of data at a lower cost.

These instructions are intended for those just wishing to run Synthea on [Amazon EC2](https://aws.amazon.com/ec2/). Those wishing to examine the Synthea source code, extend it or build the code locally should follow the [Developer Setup and Running](https://github.com/synthetichealth/synthea/wiki/Developer-Setup-and-Running) instructions instead.

## Prerequisites
 - AWS Account: You must have an active AWS account. If you don't have one, you can sign up for an AWS account on the [AWS website](https://aws.amazon.com/resources/create-account/).
 - IAM User or Role: You should have an IAM (Identity and Access Management) user or role with the necessary permissions to create and manage AWS resources. CloudFormation creates the following AWS resources: an Amazon S3 bucket to store generated output, an Amazon EC2 instance that provides the required computing power to run Synthea, and an IAM role with permissions to write data to the Amazon S3 bucket.

## Deployment

1. Download [Cloudformation template](https://github.com/awspramod/synthea/blob/master/config/aws/CloudFormation.yaml) to local drive.
2. Go to the CloudFormation console using this [link](https://us-east-1.console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks/create) 
   | :zap:        Ignore at your own risk!   |
   |-----------------------------------------|

Download the binary distribution to a local directory:

- [https://github.com/synthetichealth/synthea/releases/download/master-branch-latest/synthea-with-dependencies.jar](https://github.com/synthetichealth/synthea/releases/download/master-branch-latest/synthea-with-dependencies.jar)

![ec2-connect](https://github.com/awspramod/synthea/assets/149117390/77c41311-d676-4a44-8bd5-84803ccb559d)

# Running Synthea<sup>TM</sup>

```
cd /directory/you/downloaded/synthea/to
java -jar synthea-with-dependencies.jar
```

When you run this command, you should see output similar to the following:

```
Scanned 60 modules and 36 submodules.
Loading submodule modules/breast_cancer/tnm_diagnosis.json
Loading submodule modules/allergies/allergy_incidence.json
Loading submodule modules/dermatitis/moderate_cd_obs.json
...
Loading module modules/opioid_addiction.json
Loading module modules/dialysis.json
...
Loading module modules/hypertension.json
Running with options:
Population: 1
Seed: 1570658792125
Provider Seed:1570658792125
Location: Massachusetts
Min Age: 0
Max Age: 140
1 -- Arthur650 Carroll471 (39 y/o M) Southwick, Massachusetts 
{alive=1, dead=0}
```
This command takes additional parameters to specify different regions or common run options. Any options not specified are left at the default value.

```
java -jar synthea-with-dependencies.jar [-h]
                                        [-s seed] 
                                        [-r referenceDate as YYYYMMDD]
                                        [-cs clinician seed]
                                        [-p populationSize]
                                        [-g gender]
                                        [-a minAge-maxAge]
                                        [-c localConfigFilePath]
                                        [-d localModulesDirPath]
                                        [state [city]]
```

Some examples:

 -  `java -jar synthea-with-dependencies.jar -h` -- output help messages and command line options and quit without further processing
 -  `java -jar synthea-with-dependencies.jar Massachusetts` -- to generate a population in all cities and towns in Massachusetts
 -  `java -jar synthea-with-dependencies.jar Alaska Juneau` -- to generate a population in only Juneau, Alaska
 -  `java -jar synthea-with-dependencies.jar -s 12345` -- to generate a population using seed 12345. Populations generated with the same seed and the same version of Synthea should be identical
 -  `java -jar synthea-with-dependencies.jar -p 1000` -- to generate a population of 1000 patients
 -  `java -jar synthea-with-dependencies.jar -a 30-40` -- to generate a population of 30 to 40 year olds
 -  `java -jar synthea-with-dependencies.jar -g F` -- to generate only female patients
 -  `java -jar synthea-with-dependencies.jar -s 987 Washington Seattle` -- to generate a population in only Seattle, Washington, using seed 987
 -  `java -jar synthea-with-dependencies.jar -s 21 -p 100 Utah "Salt Lake City"` -- to generate a population of 100 patients in Salt Lake City, Utah, using seed 21
 -   `java -jar synthea-with-dependencies.jar --exporter.fhir.use_us_core_ig true` -- generate a population that exports FHIR according to the US Core R4 Implementation Guide profiles.

**[Next: Common Configuration](https://github.com/synthetichealth/synthea/wiki/Common-Configuration)**