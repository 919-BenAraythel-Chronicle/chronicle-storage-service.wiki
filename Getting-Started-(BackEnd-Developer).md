### Pre-requisites
Please ensure you have the following installed prior to cloneing this repository:
- Java IDE
- Java EE 1.8 SDK
- Maven
- Project Lombok plugin [(see instructions here)](#)
- Git

### Setting up your workspace
Clone the repo with:

`git clone https://github.com/<batch name>/chronicle-storage-service.git`

Once cloned, be sure to checkout the base branch your team will be working off of using

`git checkout -b [base-branch]`

And then pull all of the changes for the base-branch.
(If you have just cloned the repo, there is most likely nothing to pull but you should check anyways)

`git pull`

Now to create your branch! While still on the base-branch for your team, do:

`git checkout -b [your branch here] [the branch your are basing your branch off of]`

Then push your new branch

`git push`

In your code, you must have the `aws.properties` file and necessary firebase credentials that is referenced in the FirebaseInitializer file.

You are good to go!