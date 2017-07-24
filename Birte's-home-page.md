A home page for Birte where she can publish her web comics.

## Domain elements

* Author/artist (Birte)
* Web admin (Olle)
* Pictures
* Projects
* Chapters
* Tags
* Text
* Readers
* Comments
* Google Analytics and visitor statistics
* CMS (Content management system)
* Advertisement

![Domain diagram](http://i.imgur.com/XBasLF6.png)

## Examples

http://www.scurrycomic.com/scurry-comic/2017/3/20/scurry-page-104

http://www.allthatislost.com/chapter-one-page-38

http://www.praguerace.com/comic/302
## Requirements

### Must have

* License information.
* Artist information ("About me").
* Home (overview over projects, latest pics, etc).
* Possible for artist to upload new pictures.
    * Each picture can have text and date.
* Possible for readers to read comics.
* Possible for readers to leave comments.
* Projects and chapters.
* Support for desktop reading.

### Should have

* Friendly URL.
* Nice style (background, colours, etc)
* Mobile friendly.

### Could have

* E-mail list to let readers get information about updates.
* Single-page application, for more fluent reader experience.
* Support for both desktop and mobile phones.
* Links to other sites by author (tumblr, Twitter, ...).
* Tags.
* Donate button.
    * Paypal.
    * Patreon.
    * Freelance license.

### Won't have

* User registration.
* Possible for readers to rate pictures and projects.
* Store.

## Risks

* Too hard to use for artist.
* Too hard to use for reader.
* Too slow to load.
* Too long development time/too "thorough" process.

## Implementation

* Java.
* MySQL.
* CMS.
    * ~~Alfresco.~~ Needs 2 GB RAM.
    * Wordpress.
    * Spring (own coding).
* Olle's server (http://31.24.227.106/).
    * Only 500 MB of RAM.