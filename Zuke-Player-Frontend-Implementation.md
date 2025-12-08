# Zuke Player: Frontend Implementation

The frontend of the Zuke player is a modern, event-driven system built with Stimulus. It's designed to be reactive, efficient, and decoupled from the backend.

## Data Flow: From Rails to Stimulus

The connection between the Rails backend and the Stimulus frontend is simple but effective.

1.  **Backend Prepares Data**: The `ZukeController` in Rails queries the database for songs and serializes them into a JSON string (`@songs_data`).
2.  **Data Injection**: This JSON string is injected directly into the HTML of the main view (`app/views/zuke/turbo_frames/_index.html.erb`) using a `data` attribute on the `music--song-list` controller's element.

    ```html
    <div data-controller="music--song-list"
         data-music--song-list-songs-value="<%= @songs_data %>">
      <!-- ... -->
    </div>
    ```

3.  **Stimulus Reads Data**: The `music--song-list` Stimulus controller reads this JSON data from its `songsValue` and becomes the client-side source of truth for the song list.
4.  **Player Requests Data**: The `music--player` controller, upon connecting, dispatches a custom event (`player:queue:request`) to request the song queue.
5.  **List Responds with Data**: The `music--song-list` controller listens for this request and responds by dispatching another event (`player:queue:updated`) with the full song queue as a payload.

This "request-response" pattern using custom events ensures that the player and the song list are decoupled. The player doesn't need to know where the song data comes from; it just needs to ask for it.

## Stimulus Controllers

The player is composed of several Stimulus controllers, each with a specific responsibility. The main controller is `music/player_controller.js`.

### `music/player_controller.js`

This controller is the core of the Zuke player. It manages the audio playback engine and orchestrates communication between the other components.

-   **WaveSurfer.js Integration**: It initializes and manages a `WaveSurfer.js` instance, which is used for audio playback and waveform visualization.
-   **Playback Queue**: It maintains the current playback queue, the current song index, and handles shuffle and repeat modes.
-   **State Management**: It tracks the player's state (playing, paused, loading) and dispatches events to notify other components of state changes.
-   **Event Hub**: It acts as a central hub for the event-driven system, listening for requests from other components (like a "play" request from a song card) and dispatching events to update the UI (like time updates or state changes).

### Other Controllers

-   **`music--song-list`**: As described above, this controller's primary role is to act as a bridge, holding the song data from the backend and providing it to the player.
-   **`music--equalizer`**: Manages the audio equalizer, allowing users to adjust frequency bands.
-   **`music--media-session`**: Integrates with the browser's Media Session API to provide a native-like media control experience (e.g., lock screen controls on mobile).

## Event-Driven Communication

The Zuke player relies heavily on a custom event system for communication between its different components. This makes the architecture highly modular and easy to extend.

Here are some of the key events:

-   **`player:play-requested`**: Dispatched by a component (e.g., a song card) when it wants the player to play a specific song. The event's `detail` object contains the song's data.
-   **`player:queue:request`**: Dispatched by the player on initialization to ask for the song queue.
-   **`player:queue:updated`**: Dispatched by the `music--song-list` controller in response to a queue request, with the full queue in the event's payload.
-   **`player:state:changed`**: Dispatched by the player whenever its state changes (e.g., from playing to paused). UI components listen for this to update their appearance.
-   **`player:time:update`**: Dispatched continuously by the player during playback, providing the current time and duration. The time display component listens for this.
-   **`music:banner:update`**: Dispatched by the player to update the main banner with the current song's artwork and title.
-   **`audio:ready`**, **`audio:changed`**, **`audio:error`**: A set of events that signal the state of the audio engine itself, used for coordinating more complex interactions like syncing a video banner with the audio.

This event-driven approach means that a component (like a play button) doesn't need a direct reference to the player. It just needs to dispatch a standard event, and the player will handle the rest.
