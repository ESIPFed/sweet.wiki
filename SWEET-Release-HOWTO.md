# Purpose and intended audience

This document is purposed for SWEET release managers. It was originally compiled by Lewis John McGibbney <lewis dot j dot mcgibbney at jpl dot nasa dot gov> so issues should be reported to him.

# Introduction
The SWEET release procedure is not a difficult process but it is structured. The document provides all the resources, commands, etc. required to prepare and make the release and ensure that the community know what is going on along the way. It is encouraged for release managers to be familiarized with the terminal such that they can execute commands remotely.

# Preparation
Ensure that all [issues](https://github.com/ESIPFed/sweet/issues) which have been worked on within the current release cycle are labeled with the appropriate version e.g. 3.0.0. This will ensure that we can generate an accurate release report which will forever be associated with the release you are about to make. 
If no release label currently exists then merely create one from within [milestones](https://github.com/ESIPFed/sweet/milestones) and label each issue/pull request with the label.
Whilst you are doing this, you should also [create a new milestone](https://github.com/ESIPFed/sweet/milestones/new) for the next development drive. 
Once you have done this assign all pending/open issues (if any exist) for the milestone you are trying to release to this new milestone. This can be done by 
 * navigating to the [milestones](https://github.com/ESIPFed/sweet/milestones) page,
 * clicking on the current milestone you wish to release,
 * click the box to highlight all open issues,
 * assign them to the new milestone (next development drive) you created above

Next, make sure that the ```owl:versionInfo``` entry within each file appropriately matches the release version you are trying to make. The process of updating all of these can be done automatically with the following command
```
$ cd sweet
$ find . -name '*.ttl' -print0 | xargs -0 sed -i "" "s/owl:versionInfo \"3\"/owl:versionInfo \"3.0.0\"/g"
```
Basically, the above command prints out all Turtle files and then merely makes a string substitution to update the version number. Make sure you change the ```3``` and ```3.0.0``` to whatever the release version is you are trying to make.

Once you have done this, 