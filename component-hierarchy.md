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

## Signup Form
* `SignupContainer` + `SignupForm`  
  * Route: /#/signup
  * State: errors.signup

## Session Form
* SessionFormContainer
  * SessionForm

## Feed
* FeedIndexContainer
  * FeedIndex
    * FeedIndexItem

## New Post
(The desktop version doesn't have this feature, so I didn't decided where to put it in the index page.)
* FeedFormContainer
  * FeedForm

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
