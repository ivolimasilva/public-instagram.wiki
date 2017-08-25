# API

## Table of contents

* Media
  * [.get(shortcode)](#getshortcode)
* Tags
  * .info(hashtag)
  * .recent(hashtag)
  * .search(hashtag)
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