# Purpose and intended audience

This document is purposed for SWEET release managers. It was originally compiled by Lewis John McGibbney <lewis dot j dot mcgibbney at jpl dot nasa dot gov> so issues should be reported to him. The document is based off of the [official Github release documentation](https://help.github.com/articles/creating-releases/).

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

## Update all owl:versionInfo

Next, make sure that the ```owl:versionInfo``` entry within each file appropriately matches the release version you are trying to make. The process of updating all of these can be done automatically with the following command
```
$ cd sweet
$ find . -name '*.ttl' -print0 | xargs -0 sed -i "" "s/owl:versionInfo \"3.2.0\"/owl:versionInfo \"3.3.0\"/g"
```
Basically, the above command prints out all Turtle files and then merely makes a string substitution to update the version number. Make sure you change the ```3.2.0``` and ```3.3.0``` to whatever the release version is you are trying to make.

Once you have done this, commit the changes to master branch and push the changes to the remote origin master branch.

## Run robot reasoning
The purpose here is to check that the ontology is not incoherent. This will become more valuable as SWEET is further axiomatized. You can therefore run [robot](https://github.com/ontodev/robot) as follows

```
$ robot reason --create-new-ontology-with-annotations true --exclude-tautologies structural -i sweetAll.ttl -r elk -o sweetAll.ttl
```
You should check the output and generated file for any inconsistencies, errors and the like.

# Tag the release
Creating an annotated tag in Git is simple. The easiest way is to specify ```-a``` when you run the tag command:
```
$ git tag -a v3.0.0 -m "SWEET version 3.0.0"
```
Then push your tag to remote origin 
```
$ git push origin v3.0.0
Counting objects: 1, done.
Writing objects: 100% (1/1), 182 bytes | 0 bytes/s, done.
Total 1 (delta 0), reused 0 (delta 0)
To https://github.com/ESIPFed/sweet.git
 * [new tag]         v3.0.0 -> v3.0.0
```

# Create the release 
Now navigate to the [tags](https://github.com/ESIPFed/sweet/tags) area and click on the right hand side edit release notes for the version you are trying to release. From here, paste in a message which directs users to the issues related to the closed milestone for the release you are trying to make. An example can be seen at the [SWEET v3.0.0 release notes](https://github.com/ESIPFed/sweet/releases/tag/v3.0.0).

Once you have augmented the release notes, you can progress to make the official release from the same interface as the release notes e.g. Release.

# Forge a release announcement
Please make a new entry at the [Community Announcements wiki page](https://github.com/ESIPFed/sweet/wiki/Community-Announcements) an example can be seen [here](https://github.com/ESIPFed/sweet/wiki/Community-Announcements#release-semantic-web-for-earth-and-environmental-terminology-sweet-ontology-suite-v300-release).

# Make an Announcement
As release manager it is absolutely down to you to ensure that as many people as possible know about the release. This involves, but is not limited to
 * esip-semanticweb@lists.esipfed.org
 * esip-all@lists.esipfed.org
 * [esip-all Slack Channel](https://esip-all.slack.com/messages)
 * ESIP Monday announcements e.g. contact Annie Bryant Burgess with the release announcement
 * [Spatial Data on the Web Interest Group](https://w3c.github.io/sdw/)
 * [Spatial Data on the Web Working Group](https://www.w3.org/2015/spatial/wiki/Main_Page)
 * [agu-essi](https://groups.google.com/forum/#!forum/agu-essi)
 * any other relevant W3C, OGC lists
 * append new lists here...

# Any problems?
Contact Lewis John McGibbney at lewis dot j dot mcgibbney at jpl dot nasa dot gov