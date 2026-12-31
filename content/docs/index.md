---
layout: docs
title: Documentation
description: Share the feeds you follow using the standards the web already has.
visibility: unlisted
---

## Standards {#standards}

The SocialSpec project is a documentation initiative.
Our motto is <mark>documentation _first_, open source software _second_</mark>.
In other words, we would rather document conventions that leverage existing open standards than invent new ones.

FollowSpec builds on the following open standards.

**Well-Known URIs**
: FollowSpec uses Well-Known URIs (RFC 8615) to make discovery predictable.

  <learn-more ht-block href='https://www.rfc-editor.org/rfc/rfc8615'></learn-more>

**OPML 2.0**
: FollowSpec uses the Outline Processor Markup Language (OPML) subscription list format for publishing recommended feeds.

  <learn-more ht-block href='https://opml.org/spec2.opml#subscriptionLists'></learn-more>

## Specification {#specification}

### For Publishers {#publishers}

From personal websites to CMS platforms: publish a small file on your existing website.

#### Requirements {#publishing-requirements}

1.  Create an [OPML subscription list](https://opml.org/spec2.opml#subscriptionLists)

2.  Publish it at `/.well-known/following.opml`

#### Example {#publishing-example}

```xml
<opml version='2.0'>
  <head>
    <title>Jordan's recommended feeds</title>
  </head>
  <body>
    <outline text='Kottke.org' type='rss' xmlUrl='https://feeds.kottke.org/main' />
    <outline text='Daring Fireball' type='rss' xmlUrl='https://daringfireball.net/feeds/main' />
  </body>
</opml>
```

#### Recommendations {#publishing-recommendations}

<details-list name='publishing-recommendations'>

Allow [cross-origin requests (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
: Serve the file with the `Access-Control-Allow-Origin: *` HTTP response header so web apps can retrieve the OPML file using client-side JavaScript.

  ```plaintext
  Access-Control-Allow-Origin: *
  ``` 

Serve the file with the `Content-Type: text/x-opml` HTTP response header
: Providing Content-Type headers helps applications reliably identify and process OPML files.

  ```plaintext
  Content-Type: text/x-opml; charset=utf-8
  ```

Provide the `<outline htmlUrl>` attribute in addition to the `<outline xmlUrl>` attribute
: Providing an `htmlUrl` helps applications link directly to the relevant website for a given feed. 

  ```xml
  <outline type='rss' text='@calebhailey.com' xmlUrl='https://calebhailey.com/feeds/main.xml' htmlUrl='https://calebhailey.com' />
  ```

Add `<link rel>` elements to your website theme
: FollowSpec is complementary to the `<link rel>` elements that many apps already use to discover OPML subscription lists.

  ```html
  <link rel='following' href='/.well-known/following.opml'>
  <link rel='blogroll' href='/.well-known/following.opml'>
  ```

  We recommend `<link rel='following'>` _and_ `<link rel='blogroll'>` elements.

</details-list>

### For Subscribers {#subscribers}

From RSS feed readers to next-generation social experiences: discover and use the information websites share.

#### Requirements {#subscribing-requirements}

1.  Fetch `/.well-known/following.opml` with an HTTP GET request.

2.  Parse the response with a standard XML library.

#### Example {#subscribing-example}

```plaintext
GET https://jordandoe.com/.well-known/following.opml
Accept: text/x-opml
```

#### Recommendations {#subscribing-recommendations}

<details-list name='subscribing-recommendations'>

Display the feeds in a Following tab or another discovery view
: Present discovered feeds in a way that will be familiar to users of popular social media apps. 

Accept valid OPML regardless of its HTTP `Content-Type` header
: HTTP `Content-Type` headers may be missing, or may contain unexpected values. 
  Processing valid OPML regardless of `Content-Type` headers will provide a more reliable discovery experience for end users.

Use the provided `<outline text>` attribute as the display name for the feed
: Use the provided `text` attribute when displaying feeds.

  ```xml
  <outline text='@calebhailey.com' type='rss' xmlUrl='https://calebhailey.com/feeds/main.xml' />
  ```

  This feed should be displayed as `@calebhailey.com`. 

Use the provided `<outline htmlUrl>` attribute to link to feed websites, if provided
: If an `htmlUrl` value is provided, the feed should be displayed as a link, or a link to the website should be displayed alongside `xmlUrl` feed links.

  ```xml
  <outline text='@calebhailey.com' type='rss' xmlUrl='https://calebhailey.com/feeds/main.xml' htmlUrl='https://calebhailey.com' />
  ```

</details-list>

## Apps {#apps}

Apps and publishing platforms with support for FollowSpec.

**HyperTexting**
: Displays a profile view "Follows" tab for websites that support FollowSpec.

  <learn-more ht-block href='https://hypertexting.com'></learn-more>

**Micro.blog**
: Publishes FollowSpec following lists for hosted blogs.

  <learn-more ht-block href='https://help.micro.blog/t/socialspec/4507'></learn-more>

**WordPress (Plugin)**
: The SocialSpec Wordpress plugin adds FollowSpec support to any WordPress website.

  <learn-more ht-block href='https://github.com/socialspec/wordpress-socialspec/'></learn-more>

**Social Browser**
: The Social Browser (@sodir.org) profile browser supports FollowSpec. 

  <learn-more ht-block href='https://sodir.org'></learn-more>

Know another app that supports FollowSpec? [Suggest an addition](https://github.com/socialspec/followspec.org/issues).


## FAQ {#faq}

Frequently asked questions about FollowSpec.

<details-list name='faq'>

**What is this?**
: FollowSpec is part of the [SocialSpec](https://socialspec.org) family of APIs for social engagement on the world wide web.
  Each of the SocialSpec APIs can be implemented independent of one another. 
  They are single-purpose, single-file, and single-request APIs.

**Why OPML?**
: Feed readers already use OPML to exchange subscriptions. 
  Reusing that format makes following lists portable without inventing a new format.

**Why `/.well-known/following.opml`?**
: Well-known URIs provide predictable discovery endpoints.
  Learn more about [why the SocialSpec APIs use well-known URIs](https://socialspec.org/news/why-well-known-uris/) on the SocialSpec news feed.

**Why isn't CORS required?**
: Native apps and server-side applications can retrieve the OPML file without CORS.
  Allowing CORS enables web apps to retrieve the file using client-side JavaScript.

</details-list>

Have a question that isn’t answered here? [Ask us on GitHub](https://github.com/socialspec/followspec.org/issues).

## Troubleshooting {#troubleshooting}

<!-- Start with the validator to inspect what your website publishes, then check these common implementation issues. -->
<!-- [Start with the validator](https://socialspec.org/validator) -->

Coming soon.
