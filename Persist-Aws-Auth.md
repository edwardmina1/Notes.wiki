Reference this main [url](https://docs.aws.amazon.com/cli/latest/userguide/sso-configure-profile-token.html#sso-configure-profile-token-auto-sso)]


### 1.) Install aws cli 

Install [here](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

### 2.) Get aws key info 
```
a.) Go to the AWS tile on [Okta](https://gamechanger.okta.com/)
b.) Navigate to the Data.Engineer role under Data Sandbox
c.) Select Command line or programatic access
d.) AWS IAM Identity Center credentials (Recommended)
```
```bash
$ aws configure sso
SSO session name (Recommended): my-sso
SSO start URL [None]: reference above
SSO region [None]: reference above
SSO registration scopes [None]: sso:account:access
```
### 3.) Follow and accept on browser and use arrow keys to select data.engineer permissions 
```
https://device.sso.us-east-1.amazonaws.com/

Then enter the code:

XXXX-XXXX
There are 2 AWS accounts available to you.
Using the account ID 825037687633
There are 2 roles available to you.
Using the role name "Data.Engineer"
```
### 4.) Fill in the following 
```
CLI default client Region [None]: reference SSO region
CLI default output format [None]: json
CLI profile name [Data.Engineer-825037687633]: my-dev-profile (call this whatever) 
```

### 5.) Login into dev profile

`aws s3 ls --profile my-dev-profile`

### 6.) take a look

`open ~/.aws/config` 

### 7.) login 

`aws sso login --profile my-dev-profile`