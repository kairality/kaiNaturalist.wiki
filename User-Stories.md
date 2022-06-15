
* Observations
   * CREATE
       * As a logged in user I want to be able to upload my natural observations and tag them with a location to show where it came from. If I have an idea of what it is, I want to be able to suggest a taxa to the community.  
   * READ
       * As a logged in user I want to be able to see all of my observations in a grid view.
       * As a logged in user, I would also like to be able to see all my observations laid out on a map. (planned feature)
       * As a logged in user, when creating an observation, I want easy to understand validation errors if I try to submit an invalid form (photo upload fails, no location)
       * As a logged in user, I want to be able to see recent submissions from the community so that I can identify them if I am able (main grid)
   * UPDATE
       * As a logged in user, I want to be able to modify the location and description/suggested taxa of my observations.
   * DELETE
       * As a logged in user, I want to be able to delete my observations if I no longer want to share them.  There should be a confirmation when I delete an observation so that I don't do it by mistake.
* Identifications
   * CREATE
       * When viewing an observation, I should be able to add suggested identification and comments.
       * When enough IDs match on an observation, it should update the Research Grade/Verified status of the observation.
       * Only one identification should be allowed per user so that the consensus is honest.
   * READ
       * When viewing an identification, I should be able to see who made it and what they suggested.  I should be able to see details about the identification when there is a community consensus. I want to know if the ID is a **consensus agreement** (agrees with the community ID), **maverick** (the ID is neither an ancestor NOR a descendent of the community ID), **refinement** (the ID is a more specific descendant of the community ID), or an **overlap** (the ID is a less specific ancestor of the community ID, e.g. the community has if IDed an observation as a fish, an overlap ID would be "Animals" or "Vertebrates")
       * When viewing my homepage, I should be able to see recent identifications on my observations in a feed. (planned feature)
   * UPDATE
       * When viewing an observation that I have identified, I should be able to change my suggested ID to another taxa or change the comment.
   * DELETE
       * If my identification was wrong, I should be able to delete an observation that I made (with confirmation).