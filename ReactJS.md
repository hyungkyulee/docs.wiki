React is a JavaScript library for building user interfaces. It is maintained by Facebook and a community of individual developers and companies. React can be used as a base in the development of single-page or mobile applications, as it is optimal for fetching rapidly changing data that needs to be recorded.

https://reactjs.org/

***

# ReactJS App by S3 Static Hosting on AWS

## How to Deploy ReactJS App on S3 Static Hosting
### 1. Configure the AWS environment
1) Set up AWS Account : https://console.aws.amazon.com/console/home 
2) Configure AWS IAM User
  > Services -> IAM -> Add User -> create a user for this serverless hosting
    - User name: e.g. 'serverless-admin'
    - Options: 'Programmatic access', 'Attach existing policies directly', 'AdministratorAccess' 
  > Copy the 'Access Key ID' and 'Secret Access Key' (or download ".csv") to login later
3) Set up AWS Cli Development environment (for MAC)
   ```
   $ brew install awscli

   $ aws configure
   AWS Access Key ID [None]: your access key
   AWS Secret Access Key [None]: your secret access key
   Default region name [None]: your region name (e.g. us-west-2)
   Default output format [None]: ENTER
   ```

### 2. Configure App development environment
1) package installation
   ```
   $ brew install node
   $ node -v
   $ npm -v
   ```
2) Create a react app
   ```
   $ yarn create react-app [project name]
   $ cd [project name]
   $ yarn start
   ```
   > http://localhost:3000/ will show your app on localhost

3) example
```
(albert) ~/_dev/rnreference/amplifyauth $ npm install -g @aws-amplify/cli
+ @aws-amplify/cli@3.11.0
added 1826 packages from 1490 contributors in 90.732s
(albert) ~/_dev/rnreference/amplifyauth $ amplify configure
Scanning for plugins...
Plugin scan successful
Follow these steps to set up access to your AWS account:

Sign in to your AWS administrator account:
https://console.aws.amazon.com/
Press Enter to continue

Specify the AWS Region
? region:  eu-west-2
Specify the username of the new IAM user:
? user name:  kyulee
Complete the user creation using the AWS console
https://console.aws.amazon.com/iam/home?region=undefined#/users$new?step=final&accessKey&userNames=kyulee&permissionType=policies&policies=arn:aws:iam::aws:policy%2FAdministratorAccess
Press Enter to continue

Enter the access key of the newly created user:
? accessKeyId:  AKIA4C5BQN**********
? secretAccessKey:  ZTV2ysrOO3K5z7RQR8miK********************
This would update/create the AWS Profile in your local machine
? Profile Name:  default

Successfully set up the new user.
(albert) ~/_dev/rnreference/amplifyauth $ 
(albert) ~/_dev/rnreference/amplifyauth $ ls -al
total 436
drwxr-xr-x    10 albert  staff     320  1 Oct 22:07 ./
drwxr-xr-x     6 albert  staff     192  1 Oct 22:07 ../
drwxr-xr-x    12 albert  staff     384  1 Oct 22:07 .git/
-rw-r--r--     1 albert  staff     310  1 Oct 22:07 .gitignore
-rw-r--r--     1 albert  staff    2881  1 Oct 22:07 README.md
drwxr-xr-x  1028 albert  staff   32896  1 Oct 22:07 node_modules/
-rw-r--r--     1 albert  staff     619  1 Oct 22:07 package.json
drwxr-xr-x     8 albert  staff     256  1 Oct 22:07 public/
drwxr-xr-x     9 albert  staff     288  1 Oct 22:07 src/
-rw-r--r--     1 albert  staff  431776  1 Oct 22:07 yarn.lock
(albert) ~/_dev/rnreference/amplifyauth $ amplify init
Note: It is recommended to run this command from the root of your app directory
? Enter a name for the project amplifyauth
? Enter a name for the environment test
? Choose your default editor: Visual Studio Code
? Choose the type of app that you're building javascript
Please tell us about your project
? What javascript framework are you using react-native
? Source Directory Path:  ./
? Distribution Directory Path: ./
? Build Command:  
? Start Command: react-native run-ios
Using default provider  awscloudformation

For more information on AWS Profiles, see:
https://docs.aws.amazon.com/cli/latest/userguide/cli-multiple-profiles.html

? Do you want to use an AWS profile? Yes
? Please choose the profile you want to use default
⠼ Initializing project in the cloud...

CREATE_IN_PROGRESS DeploymentBucket                AWS::S3::Bucket            Tue Oct 01 2019 22:40:43 GMT+0100 (British Summer Time) Resource creation Initiated
CREATE_IN_PROGRESS UnauthRole                      AWS::IAM::Role             Tue Oct 01 2019 22:40:42 GMT+0100 (British Summer Time) Resource creation Initiated
CREATE_IN_PROGRESS AuthRole                        AWS::IAM::Role             Tue Oct 01 2019 22:40:42 GMT+0100 (British Summer Time) Resource creation Initiated
CREATE_IN_PROGRESS AuthRole                        AWS::IAM::Role             Tue Oct 01 2019 22:40:41 GMT+0100 (British Summer Time)                            
CREATE_IN_PROGRESS DeploymentBucket                AWS::S3::Bucket            Tue Oct 01 2019 22:40:41 GMT+0100 (British Summer Time)                            
CREATE_IN_PROGRESS UnauthRole                      AWS::IAM::Role             Tue Oct 01 2019 22:40:41 GMT+0100 (British Summer Time)                            
CREATE_IN_PROGRESS amplifyauth-test-20191001224039 AWS::CloudFormation::Stack Tue Oct 01 2019 22:40:39 GMT+0100 (British Summer Time) User Initiated             
⠼ Initializing project in the cloud...

CREATE_COMPLETE UnauthRole AWS::IAM::Role Tue Oct 01 2019 22:40:54 GMT+0100 (British Summer Time) 
CREATE_COMPLETE AuthRole   AWS::IAM::Role Tue Oct 01 2019 22:40:54 GMT+0100 (British Summer Time) 
⠸ Initializing project in the cloud...

CREATE_COMPLETE DeploymentBucket AWS::S3::Bucket Tue Oct 01 2019 22:41:03 GMT+0100 (British Summer Time) 
⠸ Initializing project in the cloud...

CREATE_COMPLETE amplifyauth-test-20191001224039 AWS::CloudFormation::Stack Tue Oct 01 2019 22:41:05 GMT+0100 (British Summer Time) 
✔ Successfully created initial AWS cloud resources for deployments.
✔ Initialized provider successfully.
Initialized your environment successfully.

Your project has been successfully initialized and connected to the cloud!

Some next steps:
"amplify status" will show you what you've added already and if it's locally configured or deployed
"amplify <category> add" will allow you to add features like user login or a backend API
"amplify push" will build all your local backend resources and provision it in the cloud
"amplify publish" will build all your local backend and frontend resources (if you have hosting category added) and provision it in the cloud

Pro tip:
Try "amplify add api" to create a backend API and then "amplify publish" to deploy everything

(albert) ~/_dev/rnreference/amplifyauth $ 
```