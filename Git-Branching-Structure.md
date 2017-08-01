If you want to contribute developing code to Catalyst, familiarize yourself with our branching structure, a fairly standardized one for that matter, that follows what is documented in the following article: [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/). To contribute, create your local branch and submit a Pull Request (PR) to the relevant branch (**develop** in most cases).

Up until Aug 1, 2017, there was only one main branch (master) where all the PR and branches were merged on to, which meant that master was typically out of sync with the most stable release. On Aug 1, 2017, a develop branch has been created with the most recent commits, and master is pointing to 0.1.dev6

 ![](https://www.dropbox.com/s/1iskxg2mmat9yfa/git-branching-structure.jpg?dl=1)

If you cloned the Catalyst repository before Aug 1, 2017; follow these steps to sync back to the current branching structure:
```
git branch -m master develop
git branch -u upstream/develop develop
git fetch origin
git checkout -b master origin/master
```
This is what the commands above accomplish:
* Rename local master branch to develop
* Set local develop branch to track upstream/develop
* Fetch all branches from origin
* Checkout master to track remote master