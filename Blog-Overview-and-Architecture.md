# Blog: Overview & Architecture

The blog is a key feature of the RML Portfolio, providing a platform for publishing articles and sharing information. It includes a public-facing interface for reading posts, [Backend](Blog-Backend-Implementation) and a comprehensive admin area for content management, [Admin](Blog-Admin-and-Content-Management).

## Key Features

-   **Rich Content:** Posts are written using a rich text editor (Action Text), allowing for formatted text, images, and other embedded content.
-   **Categories:** Blog posts are organized into categories, making it easy for users to find related content.
-   **Slugs for SEO-Friendly URLs:** The blog uses the `FriendlyId` gem to generate user-friendly URLs from post titles (e.g., `/blogs/my-first-blog-post`).
-   **Publishing Workflow:** Posts can be in one of three states: **draft**, **scheduled**, or **published**, allowing for a flexible content creation pipeline.
-   **Featured Post:** One post can be marked as "featured," which highlights it on the main blog index page.
-   **Automatic Table of Contents:** The system automatically generates a table of contents for each post based on the headings in the content.
-   **View Tracking:** The application tracks the number of views for each post.

## Data Model

The blog's data is primarily managed through two models: `Blog` and `BlogCategory`.

### `Blog` Model (`app/models/blog.rb`)

This is the central model for the blog.

-   **Attributes:**
    -   `title`: `string` - The title of the post.
    -   `subtitle`: `string` - A short subtitle for the post.
    -   `content`: `rich_text` - The main body of the post, managed by Action Text.
    -   `toc`: `rich_text` - The auto-generated table of contents.
    -   `processed_body`: `text` - The HTML content of the post after processing (e.g., adding IDs to headings).
    -   `published_at`: `datetime` - The date and time when the post is to be published.
    -   `featured`: `boolean` - Whether the post is the featured post.
    -   `slug`: `string` - The URL-friendly version of the title.
    -   `views_count`: `integer` - The number of views the post has received.
-   **Associations:**
    -   `belongs_to :milk_admin`: Each post is authored by an admin.
    -   `belongs_to :blog_category`: Each post belongs to a single category.
    -   `has_one_attached :blog_image`: Each post can have one primary image.

### `BlogCategory` Model (`app/models/blog_category.rb`)

This model represents the categories that blog posts can be assigned to.

-   **Attributes:**
    -   `title`: `string` - The name of the category.
-   **Associations:**
    -   `has_many :blogs`: A category can have many blog posts.

## Publishing Workflow

The status of a blog post is determined by the `published_at` attribute:

-   **Draft:** If `published_at` is `nil`, the post is a draft and is not visible to the public.
-   **Scheduled:** If `published_at` is a date in the future, the post is scheduled and will automatically become visible on that date.
-   **Published:** If `published_at` is a date in the past, the post is published and is visible to the public.

This system allows administrators to write posts in advance and schedule them for future publication.
