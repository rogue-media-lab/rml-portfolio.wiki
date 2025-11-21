# Project Setup - Production

This project is in production on Heroku. To get it running you will need a few things. There will be reason to use the Rails console on Heroku. I found the Heroku CLI tool to be very handy. I have it configured for CI/CD from the github repo. The github workflow and all actions must pass before the pipeline runs for production.

## Storage
This project does use AWS S3 for storage. Please check both the development and production environments as I may have s3 storage configured for development. If so you should return this to "*local*". Rails can be configured for several storage services. Choose your preferred  provider and add your configuration to the "*config/storage.yml*" file. I use vsCode as my IDE of choice and keep my secrets in the Rails credentials file. To access the credentials run this command in the terminal:

```bash
EDITOR="code --wait" rails credentials:edit
```

The `--wait` flag is important as it tells vsCode to wait until you are done and close the file, before wrapping thing up. If you do not use the flag then vsCode can open and close, encrypt the file before you can do anything with it.

## Database
I use PostgreSQL with a custom configuration. This should not be a issue for your development environment. I include the host, default username and default password for PG. You may want to remove these if your PG is set to use your credentials.

I have configured the solid trifecta to run from the single database for production. I have written this <a href="https://open.substack.com/pub/masonroberts/p/run-the-solid-trifecta-in-a-single?r=1f5oji&utm_campaign=post&utm_medium=web&showWelcomeOnShare=false" target="_blank">Substack Article</a> to explain that process.

For production, Rails is already configured to use the URL sting by default. As of 11/20/25 I am using the essentials 0 plan on Heroku. The app will error out until it can use the database. Once the database has been provisioned you can enter the Rails console and create then migrate the database. (*The admin is called milk_admin, and should be created with email and password*)

**Seed Data**

Currently there are three different seed files for you to review. I did not use these when setting up the project this most recent time. It will certainly save time, but not required. (*Fixing that mess is on my list*)

*It has been my experience that any 500 error in the browser is likely due to no data returned from the database.*