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
* `/routes/new`
  * `RoutesForm`
* `/routes/edit`
  * `RoutesForm`
* `/routes/:routesId`
  * `RoutesShow`
  * `CommentsIndex`
    * `CommentsIndexItem`
* `/dashboard`
  * `UsersShow`
  * `JogsIndex`
    * `JogsIndexItem`
  * `RoutesIndex`
    * `RoutesIndexItem`
  * `FriendsIndex`
    * `FriendsIndexItem`
* `/jogs/:jogsId`
  * `JogsShow`
* `/jogs/new`
  * `JogsForm`
* `/jogs/edit`
  * `JogsForm`