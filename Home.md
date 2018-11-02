# Migrating to glFusion from Geeklog
Many long time glFusion users know that glFusion started as a fork of the Geeklog project back in 2008. Since then, both projects have been on very different paths. We continue to get requests on how to migrate a Geeklog site over to glFusion. The reasons folks provide for wanting to migrate vary, generally it is because it is either too difficult to upgrade to the later versions of Geeklog or plugins they depend on such as Media Gallery are no longer supported. Whatever your reason, there are options to migrate. Before you decide to migrate to glFusion, it is important you understand some of the key differences between the two projects and risks in migrating.

**Important** Please read the entire guide on migration before attempting to migrate. Failure to follow the instructions could result in a site that is no longer functional.

## Features in Geeklog that are Not in glFusion

Geeklog has added a few features over the years that glFusion does not have. Specifically:

**Hierarchical Topics**

Geeklog supports hierarchical topics, allowing one topic to belong to another. glFusion does not support this capability.

**Multiple Topics on Stories**

Geeklog allows you to associate multiple topics per story. glFusion offers a similar feature, but only allows you to specify one (1) alternate topic per story.

**URL Routing**

Relatively new to Geeklog, and not well documented. If you use it - understand glFusion doesn't have this feature.

**Static Page Templates((

Geeklog allows one static page to be used as a template for another page. glFusion does not support this capability

## Features available in glFusion that do not exist in Geeklog

glFusion has several features and capabilities that are either not implemented in Geeklog or are implemented with reduced capabilities.

### Security / Privacy

  * glFusion undergoes several security scans and audits during each release cycle. Annual testing using HPE's Web Application Scanning tool. As far as we have been able to determine, other than the claim of 'The Secure CMS', there doesn't seem to be anything tangible in the security controls for geeklog. These two posts from geeklog.net pretty much sum up what security really means to these guys: [So-called Exploit](https://www.geeklog.net/article.php/so-called-exploit) and [How Secure?](https://www.geeklog.net/forum/viewtopic.php?showtopic=90102)
  * Privacy controls - ability for users to better manage their privacy settings in a compliant method with most laws. Privacy Plugin that allows cookie consent, export of user data and acceptance of terms / privacy policy at registration.
  * Configurable password policy - allows site admin to set the password policy that is appropriate for their site.
  * Autotag permission model that is content focused instead of user focused. For example, site admins can disable a speciifc autotag in a specific content area. You probably don't want to have a full static page included in a Media Gallery title. Content based permissions make much more sense than the user based permissions used by geeklog's auto tag plugin. Content based permissions also provide a higher level of security by ensuring only specific content types can be embedded in specific locations.
  * Out-of-the-Box bot protection with the Bad Behavior plugin that is fully integrated into glFusion. The plugin has been enhanced to include addintional user configured filtering by allowing you to create custom filters based on IP address, User Agent or URL. By combining the built in filtering capabilities of Bad Behavior with user configured filtering, this improves performance significantly since the incoming request only has to be evaluated one time.  All configuration options are also available via the glFusion Online Configuration system.
  * Improved spam prevention. glFusion uses several unique approaches to identify and block spam. 
  * glFusion never exposes the password or an encrypted version of it like Geeklog does. Geeklog still uses the encrypted password as the cookie value to authenticate a user. If the encrypted password is disclosed, it can be used to log into the system. glFusion also supports requiring administrative functions to require re-entering the admin's password. 

### Site Administration

  * glFusion has a full set of up-to-date documentation available in the glFusion Wiki.
  * Consistent Administrative interface - All administration options have the same layout / look & feel with menus and navigation making it easier to navigation between various administration functions
  * Integrated Autotag manager allowing site admins to create custom autotags and supports uploading autotags created by other users.
  * Database Administration that allows full backups to be created, conversion to / from MyISAM or INNODB databases and conversion to UTF8MB4 if supported by your database server. Geeklog did copy the glFusion database administration code several years ago but has not maintained it so it has many bugs that have not been fixed from the intiial implementation.
  * Logo Administration - the ability easily upload and modify the site logo displayed in the header.
  * Menu Builder - the ability to build custom heirarchical menus.
  * Enhanced user administration allowing a site admin to change all attributes associated with a user.
  * Global story attribute editor - ability to change certain story attributes by topic or all.
  * Visual indicator / count on submissions icon to let the admin know submissions are waiting for review.

### Features

  * glFusion undergoes extensive performance testing to ensure the system runs as efficiently as possible.
  * Ability for users with existing accounts to merge a social login
  * Static pages capabilities that include the ability to exclude a page from the search engine.
  * Ajax driven polls allowing you to embed polls in content such as stories and not require the user to navigate out of the story to answer the poll questions.
  * Story Improvements including attached story images and videos.
  * Social Integration features - including social login, social sharing and social following.
  * Significantly improved story management capabilities
  * Improved Upgrade Check capabilities - glFusion's upgrade check feature not only checks for glFusion upgrades, but also all installed plugins. 
  * Maintained plugins. glFusion plugins are kept up-to-date with both features, bug fixes and compatibility updates to ensure they drive value to the end user. Media Gallery is a great example, if has been continuously updated to support modern capabilities and has removed all the legacy Flash items.
  * More plugins - glFusion offers plugins that are not available for geeklog including Testimonials, SocialShare, Privacy, PrivateMessages, Smilies, evList, Agenda, DokuWiki Integration, Searcher, Birthdays, AStore, elFinder and External Pages. There are also several plugins that have been continuously upgraded over the years from the geeklog versions. 
  * Full PHP v7.2 and MYSQL v8 support. glFusion has been fully tested with PHP v7.2 and MySQL 8 allowing you to run the latest versions of each taking advantage of the additional perfomrance provided by each.  glFusion is also tested with the upcoming PHP v7.3 release.
  * Multiple plugins to extend and / or replace the stock glFusion search engine. 
  * Ability to style stories by topics by allowing each topic to use its own story templates.
  * Forum includes the following features not found in the geeklog version
      * Community Moderation
      * File Attachments
      * Likes feature
      * Customizable rankings / badges
  * Media Gallery includes the following features not found in the geeklog version
      * It actually works with all versions of PHP
      * No longer relies on Flash players for audio / video content
      * HTML5 drag and drop uploader
  * CAPTCHA includes the following features not found in the geeklog version
      * Math CAPTCHA - dynamically generate a simple math problem for the user to answer
  * Comments - When searching or linking to comments, geeklog still provides links to only the comments, so you cannot see what piece of content the comment applies to...glFusion links to the full source content and the comment.
 

This is just a sample of some of the improvements that glFusion has received over the years since it split from the geeklog base. Attention to detail has driven a positive user experience, with a ton of capabilities that are well documented.

## Risks of Migrations

Any time you move from one CMS to another, there are some risks.

### Character Set / Collation

Geeklog does not do any validations when it is installed to ensure the character set selected during the Geeklog install matches the character set of the database. What this means is that many Geeklog sites have a mis-matched character set configuration. The database may be UTF-8 but Geeklog is setup for latin1 or vice versa.

This generally doesn't appear to be problem until you need to restore a backup or you are migrating your data to another platform. 

The risk is there could be non-Ascii characters (most languages other than English) that will become garbled during the migration. 

#### How to Check your Character Set Configuration

Look at the end of the siteconfig.php file - located in the public_html/ directory (or the website's root directory). Near the bottom you should see:

```
$_CONF['default_charset'] = 'iso-8859-1';

```

This example shows you have Geeklog configured to use iso-8859-1 encoding.

Now check the database - usually be running a utility like phpMyAdmin.

## What Get's Migrated

The glFusion Import Utility is pretty robust in the what it migrates:

* Users and all corresponding user data - with the exception of the Admin user
* Groups - Only the core groups such as Root, Story Admin, Plugin Admin, etc.  Any user created groups on your Geeklog site will not be migrated.
* Stories
* Comments
* Topics
* StaticPages
* Polls
* Links
* Media Gallery
* Forum
* Blocks

No queued content is migrated. If you have users in the submission queue or stroes, they will not be migrated.

## What Does and Doesn't Migrate

**User Data**

 * User passwords are not migrated - users will need to use the //Forgot Password// feature to reset their passwords
 * Multi Factor Authentication Data - users who were enrolled in Multi Factor Authentication in geeklog will be reset when migrated
 * All other user data is migrated

**Configuration Data**

  * No site configuration data is migrated. You will need to configure your new glFusion installation prior to performing the migration.
  * Media Gallery configuration

**Topics**

  * If you are using heirarchical topics - they will be 'flattened' during the migration. This means the parent / child relationship will no longer exist.
  * If you have more than 1 topic assigned to a content item (such as a story), only the primary topic assignment will be migrated.

**Stories**

  * As mentioned under topics, only the primary topic will be migrated.
  * Later versions of Geeklog support additional fields that are not migrated:
      * Page Title 
      * Caching fields such as how long a story should be cached

**Groups**

  * Groups memberships for core groups and plugin admin groups (Calendar, Links, Polls, Forum, Media Gallery) are migrated.
  * No user created groups are migrated.

**Media Gallery**

  * Media Gallery Configuration is NOT migrated


**Static Pages**

  * Geeklog does not support the //Searchable// option so after migration all your static pages will be marked as searchable. 
  * Geeklog has additional attributes such as Page Title, Meta data that are not migrated.
  * Geeklog allows a static page to be used as a template to another static page - these pages will be migrated as-is, but glFusion does not support the use of a static page as a template.

**Content Syndication**

  * No content syndication data is migrated - you must recreate your syndications after migration

**FileMgmt or Downloads**

  * No support for migrating FileMgmt or Downloads plugin - if this is something you need - reach out to us in the forums and we'll see about adding it.

## How to Migrate

1. Install glFusion
2. Configuration glFusion appropriately
3. Install the Import Plugin
4. Run the import plugin
5. Copy the following data directories and all their content from the old Geeklog site:
    * public_html/images/
    * public_html/mediagallery/mediaobjects/orig/
    * public_html/mediagallery/mediaobjects/disp/
    * Do not copy the Media Gallery thumbnails - these will need to be rebuilt as noted below.
6. Verify the new glFusion site is working correctly
7. Navigate to the Media Gallery Administration page - Choose Rebuild All Thumbnails from the Batch Options menu


## Tips

1. It is best to install glFusion on a clean set of directories. Do not copy the glFusion files over your existing Geeklog files. This can create multiple risks:
    * You cannot easily go back to your old Geeklog site if something goes wrong or your decide you prefer the Geeklog environment over glFusion.
    * It will leave several orphaned files that could pose a potential security risk.
2. You must create a new database for your glFusion site. Do not try to use the old Geeklog database.
3. Verify that your Character Set configuration on the new glFusion site matches what you had on the old Geeklog site.  See Character Sets above for more information.
3. The only user that will remain on the new glFusion site after migration is the **Admin** user. Ensure you can login as the Admin user and that it has full Root access to your site. You should run the Import plugin while logged in with the Admin account.


