## Release instructions for Heroku server.

### Requisites
..* Login to [Heroku](https://dashboard.heroku.com/) with the Roborregos Team Account.
..* Download and install the [Heroku Command Line Interface.](https://devcenter.heroku.com/articles/heroku-cli)

### Release
1. Enter the project's directory.
   ```bash
   $ cd roborregos-web
   ```
2. Run the following command an login with the RoBorregos team heroku acount: 
   ```bash
   $ heroku login
   ```
Heroku uses git to deploy the content of the project, so in order to update the deploy with the latest changes you will need to run the following commands: 
1. Add the latest changes:
   ```bash
   $ git add .
   ```
2. Commit the changes:
   ```bash
   $ git commit -m "This is an example"
   ```
For deploying the latest changes on the master branch:
   ```bash
   $ git push heroku master
   ```
For deploying the latest changes on a branch other than master:
   ```bash
   $ git push heroku branchName:master
   ```
*** ´´´bash $ git push heroku branchName:master´´´ is a way to push the latest changes on a branch other than master of your local project into the master git branch managed by heroku***
