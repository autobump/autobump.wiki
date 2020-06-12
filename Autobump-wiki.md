# Welcome to the autobump wiki!

## AutobumpRebaseResult
Represents an object that holds the result of rebasing the branch of a open pull request to the master branch. 

## AutobumpResult
Represents an object that holds the result of the bumping of a repository, notably the number of bumps have been performed.

## Bump
Represents a version bump from a dependency from one version to another version.

## CommitResult
Represents an object that holds the result of committing a bump to a new branch. It holds the name of the new branch as well as the commit message. 

## DeleteBranchResult
Represents an object that holds the result of deleting a branch, notably the branchname.

## Dependency
Represents a dependency from a project or library onto another library. Only versioned dependencies are taken into consideration for Autobump. A dependency always has a name and a version. A dependency can optionally have a group. E.g. for Maven artifacts, the groupId maps onto the group field. The artifactId maps to the name field and the version maps to the version field. As another example, npm packages only have a name and a version, no group.

## GitClient
Represents an object that facilitates git actions, such as cloning a repository; creating, committing, pushing and deleting a branch, and rebasing it to the master branch.

## GitProvider
Represents an object that facilitates rest calls to the api of a git provider, such as creating a pull request or obtaining all open pull requests in a remote repository. 

## PullRequest
Represents an object created in a git provider that informs the developer that a bump has been committed and pushed on a branch. Accepting a pull request results in committing the change to the master branch. 

## PullRequestResult
Represents an object that holds the result of creating a pull request in a git provider.

##  ReleaseNotes
Represents an object that contains notes that have been published Github on the new release of a library. If available, Autobump adds release notes as a comment on pull requests.  

## ReleaseNotesSource
Represents an object that facilitates obtaining release notes for the new release of a library. 
 
## Repo 
Represents an object that represents a repository that is to be monitored by Autobump.

## Setting
Represents an object that holds a preference of a user regarding the bumping of dependencies. It may contain the uuid of a default reviewer for pull requests; whether a repository should be bumped daily; or whether (major or minor updates of) a dependency should be ignored.

## SettingsRepository
Represents an object that holds a collection of settings. 

## VersionRepository
Represents an object that holds a collection of all existing version numbers for a given dependency.

## Workspace
Represents a directory that holds various source code files and resources and work with them as a cohesive unit. A workspace is typically created from a directory on the file system as a result of a Git clone command.


