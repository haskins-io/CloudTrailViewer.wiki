Welcome to the CloudTrailViewer wiki!

CloudTrailViewer is a Java Desktop application for reading AWS CloudTrail log files.

## General Usage
There are two ways that you can use CloudTrail viewer, they are:

* Load complete log files and perform analysis on them
* Scan log files loading on the events that match a criteria

### Loading Events
You load log files by using the options on the **Events** menu. Here you can load files either from your local hard drive or from an S3 bucket.

When you load log files every event that is contained within the file is loaded into memory, this is useful if you are interested in every event that happened for a specific time range. It should be noted that loading log files can take a lot of memory, and depending on how much memory is available will depend on how many files you will be able to load.

Once you have loaded the files you have two options, you can either click the chart icon on the tool bar and get a Top X chart, or you can click the table icon and have access to the raw logging information.

### Scanning Events
Scanning events provides the ability to examine a large number of events files and to only load the events that meet a specified criteria. It is useful if you are trying to find events that match a certain criteria, such as searching for a IAM event or actions carried out by a particular user.

The menu options under the **Top** menu all use this approach.

### Security Checks
The third icon on the tool bar is the Security Scan, this allows you to examine a large amount of files quickly looking for events that might be consider a security risk, or an issue.

Currently this feature does three things:

* Finds all Errors
* Finds IAM events
* Finds Network / Security Groups events