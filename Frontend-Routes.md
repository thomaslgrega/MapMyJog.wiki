Our components are organized as follows:
* `Root`
    * `App`
        * `NavBar`
        * (main component goes here)
        * `Footer`

The following routes will render components between `NavBar` and `Footer`.
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/dashboard`
  * `UsersShow`
  * `JogsIndex`
    * `JogsIndexItem`
  * `RoutesIndex`
    * `RoutesIndexItem`
  * `FriendsIndex`
    * `FriendsIndexItem`
* `/routes/new`
  * `RoutesForm`
* `/routes/:routesId/edit`
  * `RoutesForm`
* `/routes/:routesId`
  * `RoutesShow`
  * `CommentsIndex`
    * `CommentsIndexItem`
* `/jogs/:jogsId`
  * `JogsShow`
* `/jogs/new`
  * `JogsForm`
* `/jogs/:jogsId/edit`
  * `JogsForm`