* Users
   * CREATE
   * READ
   * UPDATE
   * DELETE
* Observations
   * CREATE
       * As a logged in user I want to be able to upload my natural observations and tag them with a location to show where it came from. If I have an idea of what it is, I want to be able to suggest a taxa to the community.  
   * READ
       * As a logged in user I want to be able to see all of my observations in a grid view.
       * As a logged in user, I would also like to be able to see all my observations laid out on a map. (Plan to use React Leaflet)
       * As a logged in user, when creating an observation, I want easy to understand validation errors if I try to submit an invalid form (photo upload fails, no location)
       * As a logged in user, I want to be able to see recent submissions from the community so that I can identify them if I am able (main feed)
   * UPDATE
       * As a logged in user, I want to be able to modify the location and description/suggested taxa of my observations.
   * DELETE
       * As a logged in user, I want to be able to delete my observations if I no longer want to share them.  There should be a confirmation when I delete an observation so that I don't do it by mistake.
* Identifications
   * CREATE
       * When viewing an observation, I should be able to add suggested identification and comments.
       * When enough IDs match on an observation, it should update the Research Grade/Verified status of the observation.
   * READ
       * When viewing an observation, I should be able to see all of the suggested IDs on it.
       * When viewing my homepage, I should be able to see recent identifications on my feeds.
   * UPDATE
       * When viewing an observation that I have identified, I should be able to change my suggested ID to another taxa or change the comment.
   * DELETE
       * If my identification was wrong, I should be able to delete an observation.