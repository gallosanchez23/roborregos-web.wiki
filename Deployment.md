## Deployment instructions for Heroku server.

### Requisites
* Login to [Heroku](https://dashboard.heroku.com/) with the Roborregos Team Account.
* Download and install the [Heroku Command Line Interface.](https://devcenter.heroku.com/articles/heroku-cli)

### Release.
1. Enter the project's directory.
   ```bash
   $ cd roborregos-web
   ```
2. Run the following command and login with the RoBorregos team heroku acount: 
   ```bash
   $ heroku login
   ```
### For first time deploys
1. Create the heroku project locally:
   ```bash
   $ heroku create
   ```
This command will give you two links like the following example:

   ```bash
   https://link_example.herokuapp.com | https://git.heroku.com/link_example.git
   ```
2. Run the following command changing "https://git.heroku.com/link_example.git" with the link provided by heroku: 
   ```bash
   $ git remote add heroku https://git.heroku.com/link_example.git
   ```
### For deployment and/or updates
Heroku uses git to deploy the content of the project, so in order to update the deploy with the latest changes you will need to run the following commands: 
1. Add the latest changes:
   ```bash
   $ git add .
   ```
2. Commit the changes:
   ```bash
   $ git commit -m "This is an example"
   ```
For deploying the latest changes on `master branch`:
   ```bash
   $ git push heroku master
   ```
For deploying the latest changes on a branch `other than master`:
   ```bash
   $ git push heroku branchName:master
   ```
As mentioned before, Heroku makes deployments by the manage of the project with git. What ***_branchName:master_*** does is 
 that whatever the content of _branchName_ is, it will be pushed to Heroku's master branch.

***NOTE: Heroku only deploys its master branch, so that's why it's important that every new release is pushed to Heroku's `master`.***

## Links
* For more information about releases with Heroku visit the [Heroku's Deployment Category.](https://devcenter.heroku.com/categories/deployment) 
