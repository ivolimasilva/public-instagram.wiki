# API

## Table of contents

* Media
  * [.get(shortcode)](#getshortcode)
* Tags
  * [.info(hashtag)](#infohashtag)
  * [.recent(hashtag, limit)](#recenthashtag-limit)
  * [.search(hashtag)](#searchhashtag)
* Users
  * .info(username)
  * .posts(username)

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
}, {...]
```