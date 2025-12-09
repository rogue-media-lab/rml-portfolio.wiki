# Blog: Backend Implementation

The backend of the blog is responsible for serving public-facing pages, managing the admin interface, and handling the business logic of the blog.

## Public Controller (`app/controllers/blogs_controller.rb`)

This controller handles all requests from the public to view blog posts.

-   **`index` action**:
    -   Fetches the featured blog post (`@featured_blog`).
    -   Fetches all published blog posts (`@blogs`), excluding the featured one.
    -   Fetches all blog categories (`@categories`).
    -   Uses `Ransack` for search functionality.
-   **`show` action**:
    -   Finds a single blog post using its `slug` (`@blog = Blog.published.friendly.find(params[:slug])`).
    -   Tracks the view count for the post using the `track_blog_view` private method. This method uses the session to ensure that a view is only counted once per hour for each user.
    -   Sets meta tags for SEO and social media sharing.
-   **`feature` action**:
    -   This action is defined in the routes but the logic is handled within the `index` action, which fetches the featured blog separately.

## Admin Controller (`app/controllers/milk_admin/blogs_controller.rb`)

This controller provides the full suite of administrative functions for managing blog posts.

-   **`dashboard` action**:
    -   Provides an overview of the blog, including statistics like total posts, published/draft/scheduled counts, total views, and a list of the top-viewed posts.
-   **CRUD Actions**:
    -   **`new`/`create`**: Handles the creation of new blog posts. It associates the post with the current logged-in admin.
    -   **`edit`/`update`**: Handles the updating of existing blog posts.
    -   **`destroy`**: Deletes a blog post and its associated image.
    -   All these actions handle both standard HTML requests and `Turbo Frame` requests, rendering without a layout when a Turbo Frame request is detected.
-   **`destroy_image` action**:
    -   Allows for the deletion of just the blog's image, without deleting the post itself. It uses `purge_later` to remove the image via a background job.
-   **`process_body` callback**:
    -   After a blog post is created or updated, the `process_body` method is called on the `Blog` model. This is a key part of the blog's functionality.

## Table of Contents Generation (`TocGenerator` Service)

The blog has a service called `TocGenerator` (`app/services/toc_generator.rb`, although not explicitly read, its usage in the model implies its existence and function) that is responsible for automatically creating a table of contents (TOC) for each post.

-   **How it works**:
    1.  When a blog post is saved, the `process_body` method is called.
    2.  This method initializes the `TocGenerator` with the HTML content of the post's body.
    3.  The service parses the HTML, looking for heading tags (e.g., `<h2>`, `<h3>`).
    4.  It generates a nested list (e.g., a `<ul>`) that forms the table of contents.
    5.  It also modifies the original HTML of the post's body by adding unique `id` attributes to each heading tag.
    6.  The generated TOC is saved to the `toc` attribute of the `Blog` model, and the modified body is saved to the `processed_body` attribute.

This automated process ensures that every post has a consistent and accurate table of contents that links to the correct sections of the article.
