### Introduction

Scanning Assistant (code name: PaperBoy) is a tiny application meant to assist scanning technicians in creating frame-level metadata for newspapers during scanning.

In a mobile-compatible interface it:

+ Provides easy ways to enter Page Number, Date, Volume, Edition, and Issue Numbers as well as a means to flag a page for review and make a note.
+ Attempts to "guess" the next sequence to save time, when a new issue is begun, prompts a change in Date, Volume, Edition and Issue.
+ Stores data in SQLite, so that a batch may be resumed
+ Outputs data in tab-delimited text for import into existing workflows

### Screenshots

Create a new batch:  

![Create Batch](https://github.com/ncdhc/newspaper-scanning-assistant/blob/master/screenshots/create.PNG)

Data Entry Interface:  

![Data Entry](https://github.com/ncdhc/newspaper-scanning-assistant/blob/master/screenshots/scan.PNG)

Delete a batch:  

![Delete Batch](https://github.com/ncdhc/newspaper-scanning-assistant/blob/master/screenshots/delete.PNG)

Tab-delimited Text Output:  

![Text Output](https://github.com/ncdhc/newspaper-scanning-assistant/blob/master/screenshots/download.PNG)
