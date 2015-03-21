Configuration
-------------
The application will work as it is if you are happy to load all the CloudTrail logs files from your local machine.

If you wish to load the log files directly from an AWS S3 bucket then you will need to provide some configuration with your AWS API credentials. To do this rename the file config_example.cfg to config.cfg and provide fill in the appropriate information.

Custom Features
---------------
If you regularly check for the same events then you can use the features.json file to define custom menu items to make life easier. Any custom menu currently work as scans.

In the below example a menu called **AWS Services** is created (or if it already exists will be appended too), under this a submenu will be created (or appended too) called **EC2** which has a menu item called **Launched EC2s**. 

```
{
    "Menus": [
        {
            "Menu": "AWS Services",
            "SubMenu": "EC2",
            "Name": "Launched EC2s",
            "Actions": ["RunInstances", "StartInstances"]
        }
    ]
}
```

When the above is selected within the application you will be prompted as to the location of the log files you want to process, and all Events that have an eventName defined in the Actions will be found. Using this technique you can scan for any API command, they do not need to be for the same AWS service.

Another feature is quickly show a chart of the top X, you do this by defining a menu as follows:

```
{
    "Menus": [
        {
            "Menu": "AWS Services",
            "Name": "Launched EC2s",
            "Property": "eventName"
        }
    ]
}
```
This menu will show a chart that has the top X (defaults to 5) eventNames in all the logs scanned.