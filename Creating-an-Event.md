Event content is now managed via “Page Sections”. Any number can be created and they will appear as individual tabs on the event page.

# Event Images
Each event needs 2 images. This should be considered absolutely required.

## Featured Image
This is the image that will be used as the “Event Logo”. The primary place this will show up is on the homepage in the “Event Grid”. Any size will technically work, but the website will attempt to crap them to 800px x 800px, so it is best to follow this sizing.

## Hero Image
This is the main “banner” image that shows at the top of the event. Please try to follow these guidelines:
1. Aspect ratio should be landscape with a much larger width than height.
1. White text will be displayed over the image, so please consider this in your contrast and image brightness. Legibility is very important, so make the image darker with low contrast (especially near the middle).
1. The resolution should be no smaller than 1920px x 400px if possible, as this is the full image size on larger monitors.

# Duplicating an Event
If you want to duplicate an event in order to migrate into the new system, simply go to the “Events” page in the admin, hover over the event, and click “Duplicate”. This will create a new, duplicated event in a Draft.

# Featured Events
Events on the homepage that initially load must be featured. The website is set to integrate nicely with this, but you must do exactly the following:
1. Create a new category (if it does not yet exist, which it should) named “Featured”. Make sure the “slug” is “featured”.
1. Add any number of events to this featured category.

# To create a Page Section:
1. Create a new event, or edit an existing event.
1. Scroll to “Page Sections”
1. Click “Add Page Section”

# Page Section settings:

### Section Title
Primary title of the page section. Will show in the Tab Navigation on the event.

### Section Page Title (optional)
Optionally add a secondary title here. This will show up at the top of the page section (just under the tab navigation).

### Section ID (optional, but recommended)
ID to be used in the URL for tab navigation. It is important to follow the following standards: no spaces, no special characters, all lowercase, tabs and underscores are allowed. EG: about-us

### Content Blocks
This is where the actual content of the page is managed. More detail is supplied below.

### External Links (optional)
If you would rather have the tab link to an external page, rather than have content blocks, simply enter a URL here and the tab will directly link to an external page.

## Content Blocks
These are where you manage the actual content of the page. You can create any number of blocks. There are multiple types of blocks you can add, each one will be outlined below:

### Every block has these settings:

#### Block Title
This helps identify the block and also will show as the title above the block.

#### Hide Title (optional)
Even though the title is required, you may not always want to show it above the block. Check this box to hide the title.

#### Block ID (optional, when not global)
This is not necessary on the event page, BUT if you are managing a Global content block, this is required. It is important to follow the following standards: no spaces, no special characters, all lowercase, tabs and underscores are allowed. EG: about-us

### Regular Content
This is a content block which will show content that is edited just like main page content. You can add shortcodes, images, etc.

#### Content
The content that will be shown in the block.

### Multiple Column Content
This is a content block that can add any number of columns, so your content can show side by side. It will stack vertically on a mobile phone.

#### Content Columns
The columns in the content block. Each column has a Column Title and Column Content.

### Table
This is a content block that contains a customizable table.

#### Table
The table itself. Add any number of columns/rows.

#### Table Width
The width of the table. It will attempt to never go past full-page-width, but this can be used to adjust the maximum table width.

#### Table Positioning
How the table will align itself in the page content.

### Photo Gallery
This is a content block that contains a customizable photo gallery.

#### Photos
The photos in the gallery. Clicking “Add to gallery” will open the WordPress media frame so you can select as many photos as you like, or upload new ones!

#### Transition Animation
The animation that shows for transitions.

#### Transition Timing
The time photos show before progressing to the next.

#### Auto Play
Whether or not to auto-play the slideshow. If disabled, the user must progress through photos manually.

### FAQs
This is a content block which can be used to pull in FAQs as well as create custom FAQs that only show on the current event page.

#### Questions
Select any number of FAQs that are created from the FAQs page.

#### Questions for this page only (optional)
If you want to add special questions that only show on the current event page, add them here. They will be formatted the same way and show at the top of the FAQ list.

### Partners
This is a content block which shows a list of Partners in various Tiers.

#### Partner Tiers
Create as many tiers as you like and add partners into each tier.

### Comments
Though we have decided against showing comments on the event pages, it is still accessible if you want. This comment block has no settings and simply shows the comments and comment form.

### Athlete’s Guide
Use this to show the official Athlete’s Guide on the event. Having this as a content block allows you the freedom to not use it on some events and also to place it wherever you like in the event page sections.

### Global Content Block
This is a special content block that be shared among various events. More details about these below.

### Event Content Block
This is a special content block that uses other content blocks you create in each Event. Simply type the Block ID that you want to use (from the same event) and it will show up! This block is per-event.

# Athlete’s Guide
The Athlete’s Guide will function nearly identical to creating other content blocks. Simply scroll to the Athlete’s Guide section when editing an Event and add content blocks!

You can also set a date so that the guide will be hidden until the date you select arrives.

**IMPORTANT:** The Athlete’s Guide will not show up automatically. You will need to:
1. Add a new Page Section that will contain the guide and give it a Section ID of “athletes-guide” (no quotes). This is Section ID crucial for print-friendliness as well as easily linking visitors to the proper page and tab.
1. In this new page section, add a content block of the type “Athlete’s Guide”.

# Registration, Volunteering, and Donations
Scroll down to each of these sections. You can set them to either be a pop-up widget or an external link. If you set them to “Embed Code”, they will become pop-ups using the code you copy/paste. Recommended to get the code from Run Signup widgets, but technically any HTML code containing **one iframe element** will work.

If you do not want to use any three of these, simply don’t fill them out and they will not show up.

# Event Widgets (Pop-Ups or Modals)
These have a few names, but basically they are pop-ups. There are 2 included by default, Registration and Volunteering. Those are explained just above. You can create any number of these.

Edit these by adding a unique ID and the Embed Code. It is important to follow the following standards for the unique ID: no spaces, no special characters, all lowercase, tabs and underscores are allowed. EG: my-custom-widget

These can now be used on this page by adding a button shortcode and setting the “modal” attribute. EG: `[button modal=”my-custom-widget”]Click Me![/button]`

Important notes on the shortcode: Button must have opening and closing shortcodes (note the forward slash in the closing code), the double quotes around the unique ID are very important, the unique ID must match exactly.

# Everything Else
All of the old event settings are still editable, but will have no impact on the event once you add page sections. Until you do add page sections, the events will use the legacy system and the old settings.

Keep in mind you should still use all the settings within “The Events Calendar” settings area (Date/Time, Location, etc).
