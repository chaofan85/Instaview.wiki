# Component Hierarchy

### (__*Italic: The features on Instagram but not on the MVP list*__)

## Functional Component Hierarchy
* `Root`
  * `App`
    * `NavBar`
    * `FeedPage`
    * `Footer`

## NavBar
* NavBar 
  * Components
    * _`SearchBoxContainer`_ + _`SearchBox`_ + _`NotificationContainer`_ + _`NotificationButton`_
      * State: _`searchResult(?)`_ + _`notification`_


## Signup Form
* SignupContainer
  * SignupForm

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
