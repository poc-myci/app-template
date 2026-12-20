# app-template

Start a new app for the [delivery platform](https://github.com/poc-myci/delivery) from here. It is a small web server in Node.js. Any language works, as long as there is a `Dockerfile`.

1. Make a public repo from this template:

   ```sh
   gh repo create poc-myci/my-app --template poc-myci/app-template --public --clone
   ```

   This repo is public, and so are the addresses in its commits. Before this step, switch on "Keep my email addresses private" in [your settings](https://github.com/settings/emails), because GitHub writes the first commit for you. Then set the address that GitHub shows there with `git config --local user.email`.
2. Change the code, the `Dockerfile` and `delivery.yaml`. The image has to name its user by a number that is not 0. Push to `main`, which is still open.
3. Ask for the app in one pull request in `delivery`: see [Add an app](https://github.com/poc-myci/delivery#add-an-app). The platform then adds the workflow files and protects `main`.

Replace this file with one about your app.
