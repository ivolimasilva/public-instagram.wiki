# API

## Table of contents

* Media
  * [.get(shortcode)](#getshortcode)
  * [.comments(shortcode, limit)](#commentsshortcode-limit)
* Tags
  * [.info(hashtag)](#infohashtag)
  * [.recent(hashtag, limit)](#recenthashtag-limit)
  * [.top(hashtag)](#tophashtag)
  * [.search(hashtag)](#searchhashtag)
* Users
  * [.info(username)](#infousername)
  * [.posts(username, [limit])](#postsusername-limit)
  * [.username(id)](#usernameid)

## Media

### .get(shortcode)

* Parameters

Shortcode is used as an unique identifier for every post. Even though there's also an ID, the shortcode is the one used for queries.

```
shortcode: String - Post's shortcode from Instagram's DB
```

* Returns

This method returns information about a post (only image posts) from its shortcode. The return object uses the following schema:

```
{
  id: String - Post's ID from Instagram's DB,
  caption: String - Post's current caption,
  shortcode: String - Post's shortcode from Instagram's DB,
  image: String - URL for the post's image,
  dimensions: Object - Has properties 'height' and 'width' of the image,
  likes: Object - Has property 'count' which represents how many likes the post has,
  comments: Object - Has property 'count' which represents how many comments the post has,
  owner: Object - Has properties 'id' and 'username' that identify the owner of the post,
  timestamp: Number - Timestamp of when the post was created
}
```

### .comments(shortcode, limit)

* Parameters

```
shortcode: String - Post's shortcode from Instagram's DB
limit: Number - Number of comments to return (the most recent ones)
```

* Returns

This method returns a list of comments for a public post. The return object uses the following schema:

```
[{
  id: String - Comment's ID from Instagram's DB,
  text: String - Comment's content,
  timestamp: Number - Timestamp of when the comment was created
  owner: Object - Has properties 'id', 'username' and 'image' that identify the owner of the comment
}, {... ]
```

## Tags

### .info(hashtag)

* Parameters

```
hashtag: String - Hashtag to search for
```

* Returns

This method returns information about an existing hashtag. The return object uses the following schema:

```
{
  name: String - name of hashtag (it's the hashtag itself),
  count: Number - number of posts containing this hashtag
}
```

### .recent(hashtag, limit)

* Parameters

```
hashtag: String - Hashtag to search for,
limit: Number - Number of posts to return (the most recent ones)
```

* Returns

This method returns the _limit_ number of recent posts that use a given hashtag. The return object uses the following schema:

```
[{
  id: String - Post's ID from Instagram's DB,
  caption: String - Post's current caption,
  shortcode: String - Post's shortcode from Instagram's DB,
  image: String - URL for the post's image,
  dimensions: Object - Has properties 'height' and 'width' of the image,
  likes: Object - Has property 'count' which represents how many likes the post has,
  comments: Object - Has property 'count' which represents how many comments the post has,
  owner: Object - Has property 'id' that identify the owner of the post,
  timestamp: Number - Timestamp of when the post was created
}, {...]
```

### .top(hashtag)

* Parameters

```
hashtag: String - Hashtag to search for,
```

* Returns

This method returns the popular posts that use a given hashtag. The return object uses the following schema:

```
[{
  id: String - Post's ID from Instagram's DB,
  caption: String - Post's current caption,
  shortcode: String - Post's shortcode from Instagram's DB,
  image: String - URL for the post's image,
  dimensions: Object - Has properties 'height' and 'width' of the image,
  likes: Object - Has property 'count' which represents how many likes the post has,
  comments: Object - Has property 'count' which represents how many comments the post has,
  owner: Object - Has property 'id' that identify the owner of the post,
  timestamp: Number - Timestamp of when the post was created
}, {...]
```

### .search(hashtag)

* Parameters

```
hashtag: String - Query string to search for
```

* Returns

This method returns the existing hashtags similar to the given query string. The return object uses the following schema:

```
[{
  id: String - Hashtag's ID from Instagram DB,
  name: String - name of hashtag (it's the hashtag itself),
  count: Number - number of posts containing this hashtag
}, {... ]
```

## Users

### .info(username)

* Parameters

```
username: String - Username of an existing user
```

* Returns

This method returns information about an existing user by its username. The return object uses the following schema:

```
{
  id: String - User's ID from Instagram DB,
  username: String - User's username in Instagram,
  name: String - User's real name,
  bio: String - User's biography,
  followers: Object - Has property 'count' that represents the number of followers the user has,
  follows: Object - Has property 'count' that represents the number of users that this user follows,
  image: String - URL for the user's profile image,
  posts: Object - Has property 'count' that represents the number of posts the user has
}
```

### .posts(username, [limit])

* Parameters

```
username: String - Username of an existing user
limit: Number - Optional parameter limiting the length of the return array. If not present, the limit will be the sky. (not really, but it will fetch every post)
```

* Returns

This method returns every or a limited number of posts that the user has by its username. The return object uses the following schema:

```
[{
  id: String - Post's ID from Instagram's DB,
  caption: String - Post's current caption,
  shortcode: String - Post's shortcode from Instagram's DB,
  image: String - URL for the post's image,
  dimensions: Object - Has properties 'height' and 'width' of the image,
  likes: Object - Has property 'count' which represents how many likes the post has,
  comments: Object - Has property 'count' which represents how many comments the post has,
  owner: Object - Has property 'id' that identify the owner of the post,
  timestamp: Number - Timestamp of when the post was created
}, {... ]
```

### .username(id)

* Parameters

```
id: Number - ID of an existing user
```

* Returns

This method returns a string representing the username of the user. If the user is private, then this method will return `null`.