The site.{Environment}.config file resides in your {webroot}/config/ directory. Your blog will not work properly until you configure these settings.

The following are the settings that are currently in use for dasblog-core:

### Fundamental DasBlog settings (required)
* **Root** - This is the most important element for you to change. This element contains the external root URL of you Weblog. All relative links are built using this value, instead of relying on the URL that was used for the incoming request, because that URL may not be what we want to have, especially when the URLs come through a complex redirect.
* **Title** - Main title of the blog
* **Subtitle** - Subtitle of the blog
* **Description** - A more detailed description of the blog
* **Theme** - Allows you to select one of several  themes in the "themes" folder. You can also create your own theme folder and update this element accordingly.
* **Contact** - The email that you want to be publicly available, it also shows up in the RSS feed.
* **Copyright** - Name of the copyright owner.

### Home Page
* **FrontPageDayCount** - A number defining the maximum number of days to appear on your home page. This setting only applies to the default page and not to the category pages.
* **FrontPageEntryCount** - Number of blog posts on the home page of your blog. 
* **EntriesPerPage** - Number of blog posts on the  pages of your blog e.g \page\1, page\2, etc.
* **EnableStartPageCaching** - Uses standard web based caching on the server side (will increase memory usage).
* **ContentLookaheadDays** - Looks for future posts for this number of days into the future 
* **ShowItemSummaryInAggregatedViews** - This allows you to design a summary view for each blog post on the home page (does not impact the design on individual posts). 

### Comments
* **EnableComments** - Allow comments on your blog posts.
* **EnableCommentDays** - Once enabled comments are allowed as defined by _DaysCommentsAllowed_.
* **DaysCommentsAllowed** - The number of days a post can receive comments after publishing when _EnableCommentDays_ is enabled.
* **CommentsRequireApproval** - New comments will require admin approval before being displayed.
* **ShowCommentsWhenViewingEntry** - Shows the comments associated with a blog post by default. 
* **CheesySpamQ** - Defines a question that end users need to answer before a comment is submitted (only enabled when _CheesySpamA_ has a value).
* **CheesySpamA** - Defines an answer that the commenters need to respond with in order to submit a comment (only enabled when _CheesySpamQ_ has a value).  

### RSS
* **RssDayCount** - Defines the maximum number of days to appear in your RSS feed. This is not a “number of calendar days” value, but a cumulative value.
* **RssMainEntryCount** - The number of entries permitted in the main RSS feed.
* **RssEntryCount** - The number of entries permitted per RSS category feed.
* **AlwaysIncludeContentInRSS** - Allows you to include blog content in RSS feeds.
* **EnableRssItemFooters** - Include the message defined in _RssItemFooter_ in the RSS Feed.
* **RssItemFooter** - The message in the RSS footer
* **ChannelImageUrl** - RSS  Channel Image support, this should be the full URL to the image file that you wish to use for your channel.

### Miscellaneous
* **EnableTitlePermaLinkUnique** - Ensures all urls are unique by adding a date to the URL "\somepost" becomes "20191112\some-post".
* **AdjustDisplayTimeZone** - When set to true allows you to adjust the hours displayed by simple addition or subtraction.
* **DisplayTimeZoneIndex** - Number of hours to add or remove to match your time zone.
* **ContentDir** - The value of this entry is the relative path to the content directory and should end with a forward slash. You should not need to change this.
* **LogDir** - The value of this entry is the relative path to the log directory and should end with a forward slash. You should not need to change this.
* **BinariesDir** - The value of this entry is the relative path to the binaries directory for uploads and should end with a forward slash. You should not need to change this.
* **EnableBloggerApi** -  Enables blogging API defined in _PreferredBloggingAPI_.
* **PreferredBloggingAPI** - Select from one of three blogging APIs **MetaWeblog**, **Blogger**, and **Moveable Type**.
* **TitlePermalinkSpaceReplacement** - The space replacement defaults to "-" (e.g. "my-post-title). Also consider using "+".
* **EntryEditControl** - Options for editing your blog post in **TinyMce**, **NicEdit** or **TextArea**.







