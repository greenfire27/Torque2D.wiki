![Torque Logo](http://static.garagegames.com/static/pg/logokits/Torque-Logo_H.png)

Thank you for wanting to contribute to Torque 2D!  Please see the following for more information:

* [Launch Blog](http://garagegames.com/community/blogs/view/22166)
* [Steering Committee Charter](Steering-Committee-Charter)
* [Steering Committee Blog](http://garagegames.com/community/blogs/view/22164)

Open Source Software Agreement
------------------------------
Before contributing to the Torque 2D code base we require that you sign the *Open Source Software Agreement* on the GarageGames site.  This agreement is designed to protect the integrity of the Torque 2D project as well as GarageGames LLC.  This is a common practice with large scale open source projects such as those under the Apache Software Foundation ([individual](http://www.apache.org/licenses/icla.txt) and [corporate](http://www.apache.org/licenses/cla-corporate.txt)) and [Oracle](http://www.oracle.com/technetwork/community/oca-486395.html).

To sign the *Open Source Software Agreement* please follow these steps:  

1. Log into your account at [GarageGames.com](http://www.garagegames.com).  
2. Go to your [account settings](http://www.garagegames.com/account/settings) page.  
3. Review the Open Source Sotware Agreement on that page and fill in the required fields.  
4. While optional, it would be great if you also filled in your GitHub account name so we have a quick reference to who has already signed the agreement.  
5. Click on one of the three radio button choices at the bottom of the section.  
6. Click on the `Save` button at the bottom of the settings screen.  

It is important to note that once you have accepted the agreement it is not possible to make any changes to the information you have entered.  Unfortunately, this also means your GitHub account name at this time, although it will be moved to a separate section in the future.  For now, double check that you have entered it correctly before clicking on the `Save` button.

Branches
--------
There are two branches: *master* and *development*.  The *master* branch contains the current stable version of Torque 2D.  The *development* branch is where all work is done prior to it being moved to the *master* branch as determined by the Steering Committee.

### Using the development branch
To start using the *development* branch you will need to create your own fork of the repository:

1. Create your own fork of the Torque 2D repository by using the **Fork** button on GitHub.
2. Clone your Torque 2D fork to your computer.
3. Check out the *development* branch from the Git command line: `git checkout development`
4. Add an upstream remote: `git remote add upstream https://github.com/GarageGames/Torque2D.git`

To pull changes from the GarageGames/Torque2D *development* branch into your developer fork: `git pull upstream development`

To submit your changes back to the GarageGames/Torque2D *development* branch, use the **Pull Request** page from GitHub to make a request from your fork into the *development* branch.

### Creating a new branch for a pull request
Sometimes you've made some changes that you want to keep private and others that you want to share with everyone else.  In this case you'll need to create a new branch that you can then make a pull request from.  Here's the steps you'll need (using GarageGames as the upstream).

1. Checkout your development branch `git checkout development`
2. Get the lastest from the GG repository `git pull GarageGames development`.  You might have to merge the changes in and check in the code before you can continue.
3. Create a new branch that is a duplicate of GG development branch `git checkout -b YOUR_NEW_BRANCH GarageGames/development`
4. Cherry pick the commit that you want to create the pull request for `git cherry-pick SHA_OR_NAME_OF_COMMIT`
5. Push the commit to your remote fork `git push origin YOUR_NEW_BRANCH:YOUR_NEW_BRANCH`

Now use the GitHub website to create the pull request. Done and done.