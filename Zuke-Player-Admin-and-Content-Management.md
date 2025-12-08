# Zuke Player: Admin & Content Management

Content for the Zuke player is managed through the Milk Admin interface. This guide provides an overview of how to add, edit, and manage songs.

## Accessing the Song Dashboard

1.  Log in to the Milk Admin interface.
2.  Navigate to the **Songs** section from the main dashboard or sidebar.

This will take you to the Song Dashboard, which provides an overview of the music library, including total songs, recent additions, and completion metrics.

## Managing Songs

The admin interface provides full CRUD (Create, Read, Update, Delete) functionality for songs.

### Adding a New Song

1.  From the Song Dashboard, click the **"Add New Song"** button.
2.  Fill out the song's details in the form.

#### Song Fields:

-   **Title**: The title of the song (required).
-   **Artist**: The song's artist. You can select an existing artist or type a new name to create a new artist record.
-   **Album**: The album the song belongs to. You can select an existing album or type a new name to create one. If you create a new album, you can also assign it a genre.
-   **Users**: You can associate a song with one or more users. If a song is associated with a user, it will be considered a **private** song and will only be visible to that user when they are logged in. If no user is associated, the song is **public**.
-   **Image**: The primary image for the song (e.g., album art).
-   **Audio File**: The `.mp3` or other audio file for the song.
-   **Banner Video**: An optional video that can be displayed on the player banner.
-   **Focal Point**: You can set the focal point for the image to guide automatic cropping on different screen sizes.
-   **Credits**: A section to add attribution for the image and audio, including licenses and source URLs.

3.  Click **"Save Song"** to add the song to the library.

### Editing a Song

1.  From the song list on the Song Dashboard, find the song you wish to edit.
2.  Click the **"Edit"** link for that song.
3.  The edit form is the same as the creation form. You can update any of the song's details.
4.  Click **"Update Song"** to save your changes.

### Deleting Media Files

When editing a song, you can delete individual media files without deleting the entire song record.

-   Next to the uploaded Image, Audio File, or Banner Video, you will see a **"Remove"** or **"Delete"** button.
-   Clicking this will remove the file from the song and delete it from the storage backend. This action is irreversible.

### Deleting a Song

1.  From the song list on the Song Dashboard, find the song you want to delete.
2.  Click the **"Delete"** link for that song.
3.  You will be asked to confirm the deletion.
4.  This action will delete the song record and all of its associated media files from storage. This is a permanent action.

## How it Works: Behind the Scenes

-   **Nested Attributes**: The form for creating and editing songs uses nested attributes. This means that when you type a new artist or album name and save the song, the system automatically creates the `Artist` and `Album` records in the database for you.
-   **Active Storage**: All file uploads are handled by Rails' Active Storage. When you upload a file, it's sent to the configured storage service (e.g., Amazon S3). Deleting a file triggers a background job (`purge_later`) to remove it from the storage service, ensuring the user interface remains fast and responsive.
