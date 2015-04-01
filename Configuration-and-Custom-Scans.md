# Configuration

The application will work as it is, if you are happy to load all the CloudTrail logs files from your local machine.

If you wish to load the log files directly from an AWS S3 bucket then you will need to provide some configuration with your AWS API credentials. To do this rename the file **config_example.cfg** to **config.cfg** and fill in the appropriate information.

# Customisation
There are a couple of ways that you can customise the application:

* You can change what actions are looked for with the Security Scan feature
* You can add your own menu options with checks that you do regularly

## Security Scan
The Security Scan checks for three things:
* IAM Actions
* Network Action
* Errors

You can customise what IAM and Network actions that you are interested in. In the Configuration file there is a section called Security Scan under which are two properties: _sc.iam_ and _sc.ntw_. You can add or remove to these lists if you require, make sure to place backslash at the end if you want to wrap a long list of items onto the next line.

## Custom Menus

If you regularly check for the same events then you can use the features.json file to define custom menu items to make life easier. _Any custom menu currently work as scan_.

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

When the above is selected within the application you will be prompted as to the location of the log files you want to process, and all Events that have an eventName defined in the Actions will be found. Using this technique you can scan for any API commands, you can mixed AWS services in the same menu if you wish.

Another feature is quickly showing a chart of the top X, you do this by defining a menu as follows:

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

You can also set up a menu to look for specific phrase within an event, you do this like this:

```
{
    "Menus": [
        {
            "Menu": "Scan",
            "Name": "Find Lemming",
            "Contains": "FreeformFilter:lemming"
        }
    ]
}
```

The FreeformFilter tries to match the string anywhere with the event, if you wish to narrow your search scope down you could try this filters:

* AccountFilter
* EventNameFilter
* RegionFilter
* UsernameFilter