---
title: 'Instagram'
description: 'Why the old Instagram Access Token steps no longer work, and what to use instead on your site.'
---

## What changed

Previously, you could create a Facebook App, set up **Instagram Basic Display**, and use the **User Token Generator** to create the **Instagram Access Token** used in **Appearance → Customize → General → API Keys**.

Instagram retired the **Instagram Basic Display API** on December 4, 2024. Since that date:

- Every request to the old API returns an error, so no access token can be generated through the old flow.
- Tokens created through that API have stopped working.
- Our [Instagram Access Token generator](https://tools.uix.store/instagram-access-token/) was built on this API and is no longer available.

## What this means for your site

- The Instagram widgets and the Instagram section in your site footer load photos with the token from **API Keys**. With no working token, they can't display new photos.
- Personal Instagram accounts can't connect to Instagram's current APIs. Only Business and Creator accounts can.

## What you can do instead

### Display your feed with an Instagram feed plugin

Instagram feed plugins built on Instagram's current API handle the connection on their own and stay current when Instagram changes its rules. Install one that provides a shortcode or a block, then place it where you want the feed to appear.

### Embed posts one at a time

To show a single post without a token:

1. Open the post on Instagram.
2. Open the post menu (**...**) and choose **Embed**, then copy the code.
3. Paste the code into a **Custom HTML** block on your page or post.

Embedding works for public posts, including personal accounts. See the [Instagram Help Center](https://help.instagram.com/620154495870484/) for details.

### Connect your own account (advanced)

The replacement for the old API, [Instagram API with Instagram Login](https://developers.facebook.com/documentation/instagram-platform/overview), is meant for developers: you register your own Meta app, request access from Meta, and sign in with a Business or Creator account. Meta issues the token for your own app — there is no hosted generator that creates it for you, and personal accounts aren't supported.

:::caution
If you add a new token to **Appearance → Customize → General → API Keys**, confirm that your feed loads photos. Tokens from the new API are issued for a professional account and your own Meta app, and they don't work for personal accounts.
:::
