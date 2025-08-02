Notes:


Please try this in no production or test account to understand the behavior. 
Option 1:

  Step 1: AWS Cli Configured

  Step 2: AWS SAM CLI installed
  Install SAM: https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html
  Or 
  https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html#install-sam-cli-instructions
  
  Step 3: Create Lambda Project Using SAM
  Command:
   `sam init` 
  You can provide options inline such run-time and so on otherwise it will prompt u for details. 
  
  
  Step 4: Follow the template & Any Dependencies/libraries you can add it to the requirements.txt
  
  Step 5: Build the sam 
  `Sam build`
  
  Step 6: To Deploy
  `Sam Deploy`


Option 2: 
  
  Incase if you wanna separate infrastructure code from SAM and Use terraform I am attaching the sample zip 
  https://github.com/raobv1/Lambda-sam-terraform/blob/main/lambda_sam_terraform.zip

