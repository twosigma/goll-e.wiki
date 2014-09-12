# Dependencies
* Make sure that the VM has at least 2GB of ram allocated to it. JIRA is a bit of a resource pig.
* Change the package archive mirror from mirror.rit.edu to DigitalOcean or another provider. Mirrors doesn't appear to be working very well as of late.

## Java Setup
* Oracle JDK 7 - follow the instructions [here](https://www.digitalocean.com/community/tutorials/how-to-install-java-on-ubuntu-with-apt-get).
* Set $JAVA_HOME to "/usr/lib/jvm/java-7-oracle" in /etc/environment.

## PostgreSQL Setup
* postgresql and postgresql-contrib - follow instructions [here](https://help.ubuntu.com/community/PostgreSQL).
* Create the JIRA database user with `create role jiradbuser with createdb login password "*something*"`
* Set up the databases that JIRA requires. See [here](https://confluence.atlassian.com/display/JIRA/Connecting+JIRA+to+PostgreSQL).

# JIRA Install Instructions
* Follow the instructions [here](https://confluence.atlassian.com/display/JIRA/Installing+JIRA+from+an+Archive+File+on+Windows%2C+Linux+or+Solaris#InstallingJIRAfromanArchiveFileonWindows,LinuxorSolaris-creating_a_dedicated_user_account).
* In general, when in doubt take a look at the Atlassian Confluence page for setting up JIRA for info.