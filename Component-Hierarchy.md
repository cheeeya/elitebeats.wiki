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
    * `UserNavLinksContainer` + `UserNavLinks`
      * Route: `/#/users/:userId`
      * State: `users[:id]`, `ui`
    * `Song/User Search Bar`

## Music Bar
* `MusicBar`
  * Route: `/#/songs/:songId`
  * State: `songs[:id]`, `ui`


**Note:** All other components are rendered inside of `MainPage`