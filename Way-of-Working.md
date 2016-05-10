#Way of working on the project

On the project we will work to deliver a version. The content will be described in a issue marked by the "Requirement List" label ([#1](../issues/1)). Different deliverables are listed through means of a check-box. Every deliverable will be represented by a milestone that gets assigned a due date. ([m1](../milestones/Document way of working in Wiki)). Every milestone gets assigned to a responsible. The goal is to split the milestone in a set of issues with "Feature" labelled. Each feature should be easily deliverable.

Example delivery issue:
[[images/Issue1.png]]

Example of the milestones:
[[images/milestones.png]]

##1 Clone the repository to a local drive

```
git clone https://github.com/CubisSolutions/ambari-spark-vora.git`
```
##2 Feature/Issue realisation

When starting the realisation of an issue:

Make sure to be on the master:

```
git checkout master
git pull origin master
```
Create a feature/issue branch to start implementation/development of the issue with following convention:
- Owner initials
- issue Number
seperated by a "-"


```
git checkout -b pdp-3
```

Assign "In Progress" label on issues you are currently working on.

New files can be added to the branch or existing files can be changed:

```
git add 
```

Commit your changes to the branch using a useful messages:

```
git commit 'message'
```
You can use 'closes #_iNbr_' in the message body. The issue will automatically be closed as soon as the issue branch is merged into the master.

You can bring your branch up-to-date with changes to the master repository:
```
git checkout master
git rebase origin/master
```

The branch can be pushed to the central repository using:

```
git push origin pdp-3
```
The branch is now visible on the central repository:
[[images/pullreq.png]]

To integrate the changes in the master a pull request needs to be created after which the request can be discussed and/or finally merged in the master.

Creation of the pull request for integration with the master:
[[images/createpull.png]]

Integrating the pull with the master, possible to have discussion before integration.
[[images/mergepull.png]]


##Appendix

Configure local git to reference your github account:

```
git config --global user.email user.name@cubis.be
```

You can get a status overview on your local repository using:

```
git status
```

You can incorporate changes/new additions to a previous commit using:

```
git commit --amend
```




