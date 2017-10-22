# Component Hierarchy

### (_Italic: The features on Instagram but not on the MVP list_)


## Functional Component Hierarchy
* `Root`
  * `App`
    * `NavBar`
    * `FeedPage`
    * `Footer`

## NavBar
* NavBar 
  * Components
    * _`UserSearchBoxContainer`_ + _`UserSearchIndex`_ + _`NotificationContainer`_ + _`NotificationButton`_

## Photos
* `PhotoIndexContainer` + `PhotoIndex`
  * Route: `/#/`
  * State: `photos`, `users`
  * Components:
    * `PhotoIndexItem`
      * State: `photos[:id]`, `users[:id]`, `ui`

* `PhotoFormContainer` + `PhotoForm`
  * Route: `/#/photos/new`
  * State: errors.photoForm

* `PhotoShowContainer` + `PhotoShow`
  * Route: `/#/photos/:photoId`
  * State: `chirps[:id], `users[:id]`, ui

* `ProfileIndexContainer` + `PhotoIndex`
  * Route: `/#/users/:userId
  * State: photos, users
  * Components:
    * `PhotoIndexItem`
      * State: `photos[:id]`, `users[:id]`, ui

## Signup Form
+ `SignupContainer` + `SignupForm`
  + Route: `/#/signup`
  + State: `errors.signup`

## Session Form
* `SessionFormContainer` + `SessionForm`
  * Route: `/#/login`
  * State: `errors.session`

## Followers (Can be used in Following list too)
* FollowersIndexContainer
  * FollowersIndex
    * FollowersIndexItem

## Following
* FollowingIndexContainer
  * FollowingIndex
    * FollowingIndexItem

## Comment
* CommentContainer
  * CommentItem

## Like
* LikeContainer
  * LikeButton
