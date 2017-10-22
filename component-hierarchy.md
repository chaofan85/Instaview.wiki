# Component Hierarchy

### (_Italic: The features on Instagram but not on the MVP list_)

## Functional Component Hierarchy
* Root
  * App
    * NavBar
    * FeedPage
    * Footer

## NavBar
* NavBar 
  * Components
    * `_SearchBoxContainer_` + `_SearchBox_` + `_NotificationContainer_` + `_NotificationButton_`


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
