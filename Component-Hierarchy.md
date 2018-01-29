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
    * `Song/User Search Bar`

## Music Bar
* `MusicBar`
  * Route: `/#/songs/:songId`
  * State: `songs`, `ui`
