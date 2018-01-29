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
  * Route: `/#/songs/:songId`
  * State: `songs[:id]`, `ui`


**Note:** All other components are rendered inside of `MainPage`

## Session
* `SessionFormContainer` + `SessionForm`
  * Route: `/#/login` and `/#/signup`
  * State: `errors.login`

## Songs
* 