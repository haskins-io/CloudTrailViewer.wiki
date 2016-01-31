# Preferences
## AWS Accounts
In order to load file from an S3 bucket you will need to provide AWS IAM API credentials. You provide these via the Preference dialog. In the AWS section of the Preferences click the **+** button in the displayed form enter:

* Name : You can provide multiple sets of IAM credentials this name is to identify the account
* Account Number : The 12 digit AWS account number. This is option
* Bucket Name : The name of the bucket where the CloudTrail files are located.
* IAM Key : A IAM Key
* IAM Secret : A IAM Secret

_Note_ : The information entered here is stored in a database in your 'Home' directory so you only have to provide it once. Your credentials **are not** transmitted of your machine, don't believe me. read the code :)

## AWS Alias
If you store the CloudTrail logs from multiple accounts in the same bucket remembering which account belongs to the account number can be a pain.

The AWS Alias section of the Preferences dialog allow you to put a friendly name to an account number. This friendly name will be displayed in the S3 FileChooser dialog.

## Security
To configure what API Events are displayed on the Security Feature you use the Security section. Click the **+** button and select the AWS Service and API event that you want.

## Resources
The Resources section allow you to define which Resource management API calls are displayed on the Resources Feature. Like the security section simply click the **+** button and select the API calls you are want to display.

## Scan Ignores
This section allows you to defined what API calls are ignored as part of a scan. Either type in a specific API calls such as ListClusters or a wild-carded value such as List* 