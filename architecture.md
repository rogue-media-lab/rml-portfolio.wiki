# Project Architecture

## Base Platform
This project is built using Rails 8 with PostgreSQL for the database and Tailwind for style. I used various Rails template I created to quickly scaffold out the base. The main template will add the bundle folder to the gitignore. This greatly reduces the initial weight pushed to Github. This will break the Github workflow actions so it fixes that issue as well. This being the case you need to run bundle install when cloning this project. The other templates help with config for Tailwind and add alerts / notices functionality.
- Rails 8.2
- Ruby 3.3.7
- Tailwind CSS
- PostgreSQL

## Additional
- FFMPEG
- LibVips
- Node v22

## Feature Gems
This project uses Devise for authentication for the admin. Plans to include clients and users. Nokogiri is used in the Table of Contents service built for the blog. Ransack, Friendly ID, and Meta Tags are used in various projects but were primarily for the blog.
- Devise
- Nokogiri
- Ransack
- meta-tags
- Friendly-id

# Storage
Production will save images, videos, and audio files to S3 to cut costs from storing in the Heroku PG Database.
- AWS S3