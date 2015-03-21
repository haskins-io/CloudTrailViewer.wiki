Configuration
-------------
The application will work as it is if you are happy to load all the CloudTrail logs files from your local machine.

If you wish to load the log files directly from an AWS S3 bucket then you will need to provide some configuration with your AWS API credentials. To do this rename the file config_example.cfg to config.cfg and provide fill in the appropriate information.

Custom Features
---------------
If you regularly check for the same events then you can use the features.json file to define custom menu items to make life easier.