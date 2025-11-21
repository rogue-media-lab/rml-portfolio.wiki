# Project Setup - Development

This is a Rails 8 project using Tailwind and PostgreSQL. See [architecture](architecture) for more information. I would recommend having FFMPEG, LibVips, and Node v22 or greater.

Fork and Clone the repo. The gitignore does ignore the bundle folder, so cd into the project and run bundle install. 

The database is configured to include host, default username and default password. Migrate the database after creation.

Check the development.rb file in environments and ensure storage is local as it may be set to look for s3.

There are several seed files for you to review. You can use these to create your own as I have not got to cleaning up that mess yet. You need a admin which you can create in the Rails console. The admin model is called milk_admin.

All CRUD actions are managed through the admin dashboard.