# HAFS GitFlow Rational

The HAFS development takes advantage of the forking capability in GitHub to have a central authoritative HAFS repository that supports the main development activities and operational implementations, and a trusted HAFS community fork that mainly provides community support and public releases. Besides, developers can fork either from the authoritative repository or from the trusted community fork for individual feature (or capability) development, which can be integrated back into the authoritative repository or the trusted community fork. The code managers will coordinate and make sure the authoritative repository and the trusted community fork are synced frequently. 

For the HAFS repository management, we strictly follow the GitFlow processes for both the authoritative repository and the trusted community fork. This not only sets strict standards providing code managers with clear instructions on how code management should be done, but also provides developers with procedures on how to conduct forking/branching for their HAFS developments as well as on how to integrate their developments back into the authoritative repository or the trusted community fork. 

## What is GitFlow?

The idea of GitFlow originated from a blog that was written by Vincent Driessen in 2010. The original blog can be seen [here](https://nvie.com/posts/a-successful-git-branching-model/). GitFlow is a philosophy for managing branches in a development repository. It is very clean and straightforward and has been adopted as the standard for code management all over the world. The figure from Vincent’s blog is reproduced below.  

This is not a new idea and many code development communities are well aware of this approach. While the main idea has been for getting codes released for the public, the same principles apply for getting codes ready for transition to operations.  At its heart, the concept of GitFlow is a series of branches with strict functions.

**develop**: This is the main development trunk. All code development uses this branch for syncing and coordinating. This is different from the **master** in very definite ways. Updates to **develop** can only be done by the code manager after the code has been approved by a team of assigned reviewers.

**master**: This is the branch that is the mature part of the development. It is the one that will either be released to the public or be put in operations etc. It is updated much less frequently than the **develop** branch. It follows a strict testing protocol process before it is updated. Updates to **master** can only be done by the code manager after all the tests have been completed and reviewed by assigned reviewers.

**feature**: These are the branches where developers work. They are always created off of the **develop** branch to develop new ideas. 

**release**: This branch is created once the development reaches a certain stage that you are ready to “freeze” the code for a) release to the community and b) transition to operations. A release branch is where detailed exhaustive testing happens and bugs are fixed. This branch keeps getting merged back to **develop** to ensure that bug fixes get back to the main development trunk. 

**hotfix**: This is a bugfix branch that is only created from the **master**. This is to address immediate fixes that were overlooked in the testing process (it will happen, rest assured). 

![A GitFlow branching strategy taken from Vincent Driessen’s blog](https://nvie.com/img/git-model@2x.png)
Figure 1. A GitFlow branching strategy taken from Vincent Driessen’s blog

## So how does it work?

In the figure illustrated above, we started from a release version 0.1 in the **master**, from which a **develop** branch was created. You can alternatively start from a **develop** branch and then create a **master** at the end of the development process. Either way is fine as long as there is a starting point. 

Once development starts, you create your feature branches off of **develop** and that follows the standard development process. Once **feature** branches are incorporated into **develop**, they should be deleted. This is very very critical. **Feature** branches should be just that, addressing a specific development (or fix). If they are not deleted they tend to become permanent branches and it becomes difficult to isolate issues. For example, if developer A is working on multiple capabilities using a single **feature** branch, and then tries to put them all back into the **develop** branch, and it breaks code functionality then it becomes very difficult to address which one of the developments was responsible. Having temporary **feature** branches also ensures that new development starts from the top of the **develop** branch by forcing developers to create new branches. Monitoring dormant **feature** branches becomes a large and burdensome task for the code managers so it is imperative that some level of self-policing be undertaken. During development process developers should regularly sync their **feature** branch with the **develop** branch to ensure that they stay abreast with other developments and avoid nasty surprises during the merge back with the **develop** branch.

At some point in the development process, the development team feels comfortable enough to have a release to the public (or to transition a model to operations). At this point, a **release** branch is created. The purpose of the **release** branch is to isolate it from regular development. In that sense, the **release** branch should be created only once from the **develop** branch and not regularly updated from **develop**, except under strict circumstances. The **release** branch is where extensive testing occurs. In the operational environment, this is where the retrospectives are run. The **release** branch is used primarily to prepare the model for final release so ideally, it has bug fixes and enhanced documentation, all of which should regularly go back to **develop**. It will happen that there may be a feature needed in the **release** branch that was discovered during the testing phase. In those instances, it is ok to create a **feature** branch off of the **release** branch, ensure that it works, and put this back into the **develop** branch as well. In rare instances, you may want to update the **release** branch with the **develop** branch during the testing process. This should be done very carefully as answer changing results may require restarting of the testing process. Due to the risks involved, we do not recommend regular updating of the **release** branch with the **develop** branch [Note, the other way around, that is the regular updating of the **develop** branch with the **release** branch should continue to happen].

Once all testing is complete, the **release** branch should then be sent to the **master** and a new tag created. Note that the **master** is not created directly from **develop** but follows the **release** branch approach to ensure thorough testing. After the merge with **master** and the creation of a new tag, the **release** branch should be deleted for the same reasons enumerated in the **feature** branch discussion.   

Once the code is released or is in operations or both, there will be instances when an immediate bugfix is needed (this is guaranteed to occur). The **hotfix** branch is for that purpose. The **hotfix** branch originates only from the **master**. In fact, this is the only branch that is ever created from the **master**. Its purpose is to address a critical necessary issue and it should be treated like an emergency fix. Once the fix is ready then that is propagated to both the **master** and the **develop** branches [Note, if the **hotfix** was done in the middle of a **release** branch testing then you may have to put this fix in the **release** branch as well]. Once again the **hotfix** branch is deleted as soon as it has finished merging into the other branches.

The **master** and **develop** are the two main branches for an authoritative repository, and updates to these repositories can only be done by the code manager(s). The **develop** is what we have traditionally referred to as the trunk in svn and serves the same purpose. It is the branch from where all development happens and is tracked. The **master** is the very stable version of **develop**, it will not have all the latest developments, but the features in **master** would have been thoroughly tested. Separating out the “master trunk” into two branches, **develop** and **master** also makes for much easier management as operational/release tags will always come from the **master**, and new developments will always begin from **develop**.

## Branch Naming Convention

Following a strict naming convention across all the repository/forks is recommended for several reasons:
* It provides a habit and discipline to follow the GitFlow process enumerated above 
* It allows developers to clearly identify which branch is which without having to regularly engage with the code manager
* In repositories with multiple code managers confusion is avoided and thus there are no single points of failure

With that in mind the following naming convention is adopted:
* **develop** for the develop branch
* **master** for the master branch
* **feature**/[name] for feature branches
* **release**/[name] for release branches
* **hotfix**/[name] for hotfix branches
* **support**/[name] for support branches

We recommend that HAFS code managers and developers follow this broad guideline. The specific name for an individual branch should be straightforward so that one can easily identify the issue the branch is trying to address.  

