* `Root`
  * `App`
    * `NavBar`
    * (main component)
    * `Footer`

The routes below will render the components between `NavBar` and `Footer`:

* `/`
  * `Main`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/:username`
  * `ProfileComponent`
  * `PhotoIndex`
    * `PhotoIndexItem`
* `/homefeed`
  * `PhotoIndex`
    * `PhotoIndexItem`
* `/photos/new`
  * `PhotoForm`
* `/photos/:photoId/edit`
  * `PhotoForm`
* `/photos/:photoId`
  * `PhotoShow`
    * `CommentIndex`
    * `CommentForm`
