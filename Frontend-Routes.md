# Frontend Routes

Our components are organized as follows:
* `Root`
    * `App`
        * `Navbar`
        * (main components)
        * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`
* `/`
    * `Home`
* `/login`
    * `SignupForm`
* `/signup`
    * `SessionForm`
* `/feed`
    * `PinIndex`
        * `PinIndexItem`
* `/users/:userId`
    * `Profile`
    * `BoardIndex`
        * `Board`
    * `PinIndex`
        *`PinIndexItem`
* `/boards/new`
    * `BoardForm`
* `/boards/:boardId`
    * `BoardShow`
* `/boards/:boardId/edit`
    * `BoardForm`
* `/pins/new`
    * `PinForm`
* `/pins/:pinId`
    * `PinShow`
* `/pins/:pinId/edit`
    * `PinForm`