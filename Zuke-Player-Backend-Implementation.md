# Zuke Player: Backend Implementation

The backend of the Zuke player is built on Ruby on Rails and is responsible for data management, business logic, and serving data to the frontend.

## Data Model (`Song.rb`)

The `Song` model is the heart of the Zuke player's data structure. It uses Active Storage to handle associated media files.

### Key Attributes and Associations:

-   **`title`**: `string` - The title of the song.
-   **`artist`**: `belongs_to` - The artist of the song.
-   **`album`**: `belongs_to` - The album the song belongs to (optional).
-   **`genres`**: `has_many` - The genres associated with the song.
-   **`users`**: `has_and_belongs_to_many` - Used to manage access for private songs.

### Active Storage Attachments:

The `Song` model uses Active Storage for managing its media files. This is a key feature for the Zuke player.

-   **`image`**: `has_one_attached` - The primary image for the song (e.g., album art).
-   **`audio_file`**: `has_one_attached` - The actual audio file for the song.
-   **`banner_video`**: `has_one_attached` - An optional video banner for the song.

### Nested Attributes:

The model accepts nested attributes for `artist` and `album`, allowing these associated records to be created or updated simultaneously with a song.

-   `accepts_nested_attributes_for :artist`
-   `accepts_nested_attributes_for :album`

This simplifies the form handling in the admin interface.

## Controllers

There are two main controllers that manage the Zuke player's functionality: one for the public-facing player and one for the admin interface.

### Public Controller (`ZukeController.rb`)

This controller is responsible for handling all public-facing requests for the Zuke player.

-   **`music` action**: This is the main action that powers the player.
    -   It fetches the songs based on the current user (if logged in), or only public songs if no user is logged in.
    -   It prepares a JSON payload (`@songs_data`) containing all the necessary information for the frontend, including song metadata and URLs for the Active Storage attachments. This payload is then passed to the Stimulus frontend.
-   **Turbo Frame Actions**: The controller has several actions (`artists`, `albums`, `genres`, `songs`, `about`, `search`) that are designed to respond to Turbo Frame requests. These actions render partials and allow different sections of the player to be updated independently without a full page reload.

### Admin Controller (`MilkAdmin::SongsController.rb`)

This controller provides the administrative interface for managing songs. It's a standard Rails CRUD controller with some additional features.

-   **CRUD Actions**: Provides the standard `index`, `new`, `create`, `edit`, `update`, and `destroy` actions for songs.
-   **Dashboard**: A `dashboard` action provides an overview of the music library, with statistics and trends.
-   **File Deletion**: Includes custom actions (`destroy_image`, `destroy_file`, `destroy_banner_video`) to purge individual Active Storage attachments from a song. This is done via a background job (`purge_later`) to avoid blocking the server.
-   **Strong Parameters**: The `song_params` method carefully filters the permitted attributes, including the nested attributes for `artist` and `album`, ensuring security.

## Routing (`routes.rb`)

The routes for the Zuke player are defined in `config/routes.rb` and are separated into public and admin sections.

### Public Routes:

All public routes are nested under the `/zuke` path.

```ruby
resources :zuke, only: [ :index ], controller: "zuke" do
  collection do
    get "music", to: "zuke#music", as: :music_list
    get "songs", to: "zuke#songs", as: :music_songs
    get "artists", to: "zuke#artists", as: :music_artists
    get "albums", to: "zuke#albums", as: :music_albums
    get "genres", to: "zuke#genres", as: :music_genres
    get "about", to: "zuke#about", as: :music_about
    get "search", to: "zuke#search", as: :search
  end
end
```

### Admin Routes:

The admin routes are namespaced under `milk_admin` to keep them separate from the public-facing application.

```ruby
namespace :milk_admin do
  resources :songs, only: [ :index, :new, :create, :edit, :update, :destroy ] do
    member do
      delete :destroy_image
      delete :destroy_file
      delete :destroy_banner_video
    end
  end
end
```
