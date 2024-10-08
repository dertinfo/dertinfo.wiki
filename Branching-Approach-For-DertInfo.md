As a contributor for DertInfo repositories you will be able to create and edit branches. We operate a feature branch mechansim where the main branch is protected and changes can only be made to the main branch via Pull Request(PR). 

## Get the latest Version of main

If you have already clones the repository to start a feature branch please:

Get the latest of the main branch using "git pull"

## Create your feature branch

Create your new feature branch using the prefix format "fix/", "feature/", "docs/", "upgrade/" then the date and a brief description of the branches purpose. 

Examples:
- fix/20241008-14-address-load-times (A branch to address Issue 14 which is a bug that was created on the 08th October 2024 and addresses load times)
- feature/20240912-34-codespaces-update (A branch to address issue 34. Started on the 12th of September and is a codespaces update)
- docs/20240812-update-readme (A branch that doesn't address a particular issue but updates documentation. e.g. A spelling error)
- upgrade/20240712-23-angular-to-18 (A branch that has no functional changes but is an upgrade to an artefact)

Using this approach is intended to allow us to easily keep on top of branches in order that.

- The type of branch gives some indication of the work in that branch and what to expect when looking at it. 
- The date allows identification of old branches without looking into the change history and supports pruning of branches. 
- The issue number helps tying back to the issue and if branches aren't deleted when issues are closed
- The description against as some indication of what to expect in the branch. 

Any changes and improvements to this are welcome as I understand that github supports some specific naming conventions and we can gain/bind some improved automated behaviours based on this approach. (Room for improvement here. This is just a starting point so suggestions welcome.)

## Prepare for Pull Request

If you have completed your work on the branch make sure to:

* Switch back to main. 
* Get the latest version of main
* Merge main into your branch
or
* Rebase your code changes onto the current main.

It's not currently enforced but we're considering a forward only commit history on the main branch in order to ensure that we keep a clean change history 

## Raise a Pull Request

Once you are sure that your changes will not cause conflicts raise a Pull Request. This will notify contributors to the project that there is a pull request for review. In order to be able to complete the pull request you must get approval from one other contributor before the pull request can be merged. There are also some automated checks that will run on your PR for static analysis and secrets scanning and if issues found the PR will not be able to be merged.

One you have your PR reviewed and approved you can complete the PR. 

## Close the Pull Request

When you close your PR and the code is merged into main then this will trigger a number of pipelines. 

Each project defines the pipelines as code and are located in the root of the repository under /pipelines. You have the ability to inspect and make changes to those pipelines however please discuss pipeline changes in the discussions boards as you are likely to need support with any changes. 

You will be able to see which pipelines are available for each project by looking into the pipelines folder. 

At the time of writing all pipelines are implemented in AzureDevOps using YAML pipeline definitions as discussed. 

These pipelines are:

### Docker Pipeline
 
This pipeline will take your code and rebuild and publish the docker image for the project that is located at docker-hub ensuring that when other people are running the other bits of the environment your changes are included in those bits.

For example if you make a change to the api and complete that PR, your changes will be added to the main branch for the API and this pipeline will rebuild and publish dertinfo/dertinfo-api image to docker hub with the "latest" tag. Anyone then running the API as part of their environment can get your changes by updating the image they are using for the API. I note that if they have an existing setup they will need to deliberately update their image. However if they are running in a new codespace it will always get the latest image. 

(In time we can apply proper versioning to these docker images) 

### Release Pipeline

This pipeline will deploy the artefact to the staging environment for testing in conjunction with the latest versions (main branches) of all the services that form part of the estate. Following merge of your PR you can fully validate on the staging sites that your changes are behaving as you expect with appropriate and feature rich data. 

There is a manual gate on this pipeline that must be approved by David Hall at this time to release the changes into the production environment. 

(I hope to change this to allow others to approve this promotion to production is due course. The reason for this manual gate is to protect the production environment in the event of other things going on that the contributor may not be aware of, cost reasons as hosted in cloud services and work quality. Any suggestions on how we improve this process is most welcome.)

Currently we do not use docker in staging and production for any of the services as we're using the cloud native services of static web apps for the Single Page Applications (SPAs) and App Service running .NET for the API, along with Azure SQL for the DB it offers little benefit and increases cost to utilise containerised solutions at this time. (e.g Container instances, AKS, Container Apps)

### Infrastructure Pipeline

In some cases where we have supplied infrastructure-as-code then there are infrastructure pipelines looking for changes to that infrastructure. These are located in the "infra/bicep" directory in the repositories. 

This pipeline looks for changes in these folders and will rollout those changes to the staging and production environments. Please be vigilant in making changes to these directories and when approving PRs. 

We hope to expand the infrastructure-as-code coverage in order that if DERTInfo as itself or a derivative would be useful for someone else then they should be able to create a fully working clone of the application in their own Azure hosting (and with a little work potentially other clouds through containerisation)


## Notification your changes are Live

Once you're changes have been promoted to live via promotion by David Hall he will add a comment on the issue stating that it's been promoted and mention you using the @ mechanism so that you should be notified (depending on your settings)

(As with all these things any advise on how we make this a better flow would be greatly appreciated )

