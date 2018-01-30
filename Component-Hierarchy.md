# React Component Hierarchy

## Functional Component Hierarchy
* `Root`
  * `App`
    * `NavBar`
    * `MainPage`
    * `MusicBar`

## Nav Bar
* `NavBar`


  * Components:
    * `SessionButtonsContainer` + `SessionButtons`
      * State: `session`
    * `UserNavLinksContainer` + `UserNavLinks`
      * Route: `/#/users/:userId`
      * State: `users[:id]`, `ui`
    * `Song/User Search Bar`
      * Route: `/#/`
      * State: `ui`
      * Components:
        * `UserSearchIndexItem`
        * `SongSearchIndexItem`

## Music Bar
* `MusicBar`

  * Components:
    * `SongIndexItem`
      * Route: `/#/songs/:songId`
      * State: `songs[:id]`, `ui`


**Note:** All other components are rendered inside of `MainPage`

## Session
* `SessionFormContainer` + `SessionForm`


  * Route: `/#/login` and `/#/signup`
  * State: `errors.login`

## Songs
* `SongIndexContainer` + `SongIndex`


  * Route: `/#/stream`
  * State: `songs`, `users`
  * Components:
    * `SongIndexItem`
      * State: `songs[:id]`, `users[:id]`, `ui`


* `SongShowContainer` + `SongShow`


  * Route: `/#/songs/:songId`
  * State: `songs[:id]`, `users[:id]`, `ui`
    * Components:
       * `CommentIndexContainer` + `CommentIndex`
         * Route: `/#/songs/:songId/comments`
         * State: `comments`, `songs`
         * Components:
           * `CommentIndexItem`
           * State: `comments[:id]`, `songs[:id]`, `ui`


* `SongUploadContainer` + `SongUpload`


  * Route: `/#/songs/new`
  * State: `errors.songupload`

## Comments
* `CommentIndexContainer` + `CommentIndex`
  * Route: `/#/songs/:songId/comments`
  * State: `comments`, `songs`
  * Components:
     * `CommentIndexItem`
     * State: `comments[:id]`, `songs[:id]`, `ui`

## Side Bar
  * `SideBar`


    * Components:
      * `UsersIndexContainer` + `UsersIndex`


        * Route: `/#/users/usersId`
        * State: `users`, `songs`
        * Components: 
          * `SongIndexItem`
            * State: `songs[:id]`, `users[:id]`, `ui`