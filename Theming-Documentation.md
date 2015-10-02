[Theming Documentation](theming-documentation)

## Table of Contents

- **[Steps to create new theme](#steps-to-create-new-theme)**
- **[Theme folder](#theme-folder)**
- **[GTV Templates](#gtv-templates)**
- **[Module Video](#module-video)**
- **[Module Playlist](#module-playlist)**
- **[Module Ad](#module-ad)**
- **[Module Article](#module-article)**
- **[Module Beta Splash](#module-beta-splash)**
- **[Module Category](#module-category)**
- **[Module Content Gliders](#module-content-gliders)**
- **[Module Interactive Poll](#module-interactive-poll)**
- **[Module Page](#module-page)**
- **[Module Social Share](#module-social-share)**
- **[Module Mixed Content](#module-mixed-content)**
- **[Module User](#module-user)**
- **[Module Channel](#module-channel)**
- **[Slider split up directive](#slider-split-up-directive)**
- **[Upload Theme](#upload-theme)**
- **[Theme Actions](#theme-action)**


## Steps to create new theme
- Copy the folders `css`, `email_templates`, `fonts`, `img`, `templates` from main site(GTV) and paste it into your new theme folder.
- Create theme. json file with your theme details which is explained below.
- Create js folder with `custom.js` and include the custom file in `templates/module_js_files.html`. If any new library file need means add the file in js folder and include it in `templates/module_js_files.html` file.
- Add `your_theme_name.less` file in css and import the less file in `bootstrap.less` file.

## Theme folder
- theme.json
- css
- email_templates
- fonts
- img
- js
- templates

### theme.json

The content of the file is used in admin side theme listing page. For example, content should look as follows
```javascript
{
	"name" : "your_theme_name",
	"description" : "your_theme_description",
	"screenshot" : "your_theme_screenshotname.png",
	"author" : "",
	"authorEmail" : "",
	"authorUrl" : ""
}
```
Here, 
	
- `name` - theme name which is displayed in admin side theme listing page to differentiate the name. 
- `description` - theme description for understanding purpose. 
- `screenshot` - theme's home page screenshot image name with an extension which is displayed in admin side theme listing page. The file must in your new theme img folder.
- `author`, `authorEmail`, `authorUrl` for documentation standards.

### css

This folder contains bootstrap css library files with `custom.less`, `custom-reponsive.less` files. This files are copied from main site(GTV) and all the main site custom styles are in `custom.less` and `custom-reponsive.less` files. If any new style need to add in your theme means add one new file as `your_theme_name.less` and import in `bootstrap.less` file. 

Add following code at the end of your theme folder `bootstrap.less` file
```css
@import "custom.less";
@import "custom-responsive.less";
@import "your_theme_name.less";
```

If any new library file needed means put the new file in css folder and include the new file in `templates/module_css_files.html`.

For example:
```html
<link rel="stylesheet" type="text/css" href="themes/your_theme_folder_name/css/new_file_name.css">
```

If you have changed anything in the .less file you must run this grunt command `grunt theme:your_theme_name` which will create the new bootstrap.css file to run the site with your new changes.

### email_templates
Initially copy the email_templates folder from main site(GTV) and paste it inside your theme folder. If you want to change the email content as per your new theme means you can change the file. The email from address, subject everything will manage by admin side only content is handled here.

###  fonts
All fonts related files are in this folder. You can import the fonts using `@font-face` in `custom.less` or in `your_theme_name.less` file. 

### img
Intially copy the img folder from main site(GTV) and paste it inside your theme folder. If you want any additional images for the theme means you can add it into this folder.

### js
Js folder should contain one `custom.js` file. Here we put all the theme related javascript/jQuery code, which need to include in `templates/module_js_files.html` file. 
```html
<script type="text/javascript" src="themes/your_theme_folder_name/js/custom.js"></script>
```
You may also add any js library files into it and must include in `templates/module_js_files.html` file to make it work.
```html
<script type="text/javascript" src="themes/your_theme_folder_name/js/new_file_name.js"></script>
```
xload function is used to run the code after the all the files loaded. So if you want run any js code after all js loaded means you should put the code inside the xload function. You may call this xload function in runtime or after the html loaded(example : after ng-repeat) by add the `xload-custom-js` attribute in your html tag.

Add this function with your script in the `custom.js` file.
```javascript
function xload(){
	// Your script need run after your template loaded 
        // For example, script after ng-repeat complete 
}
```
For example, you can include it in runtime as follows
```html
<div xload-custom-js ng-repeat="video in videos">
	-- your template --
</div>
```
### templates
Templates contain all default html files which need to run the theme initially. You can change any of the file as per your theme standard. `module_js_files.html` and `module_css_files.html` are major html file which is used to include your theme related js and css files respectively.

## GTV Templates
Major pages and their templates are mentioned below:

1. Home page 
 - URL      :  `/#!/`
 - Template : `templates/home.html`
2. User view page
 - URL     : `/#!/users/username`
 - Template: `templates/users_view.html`
3. Channel view page 
 - URL     : `/#!/channels/channel_slug`
 - Template: `templates/channels_view.html`
4. Playlist view page 
 - URL     : `/#!/playlists/playlist_id`
 - Template: `templates/playlists_view.html`
5. Video view page 
 - URL     : `/#!/videos/video_id`
 - Template: `templates/videos_view.html`
6. Menu Channel
 - URL     : `/#!/menus/channels`
 - Template: `templates/menus_channels.html`
7. Menu channel genre page
 - URL     : `/#!/menus/channels/genre/genre_id`
 - Template: `templates/menus_genre_channels.html`
8. Menu Playlist
 - URL     : `/#!/menus/playlists`
 - Template: `templates/menus_playlists.html`
9. Menu playlist genre page 
 - URL     : `/#!/menus/playlists/genre/genre_id`
 - Template: `templates/menus_genre_playlists.html`
10. Menu Categories
 - URL     : `/#!/menus/genres/genre_id`
 - Template: `templates/menus_genres.html`
11. Search page:
 - URL     : `/#!/search/keyword/search_keyword`
 - Template: `templates/search.html`

## Module Video

#### **Syntax**:

```html
<div id="parentId" ng-if="is_create_scope">
  <module-video dom_parent_id="parentId" parameters[optional]></module-video>
</div>
```
#### **Description**:

To display set of videos based on your input. The input is passed as parameters. Following parameters are allowed.

#### **Example**:

```html
<div id="parentId" ng-if="is_create_scope">
  <module-video dom_parent_id="parentId"></module-video>
</div>
```

### Parameters:
- **username** (optional)

Type: String; Default value: null

To display the user favorite videos of the current network using their username.

```html
<div id="uservideosList" ng-if="is_create_scope">
  <module-video dom_parent_id="uservideosList" username="your_user_name"></module-video>
</div>
```
You may use this given username in the template file by `{{video_username}}`

- **user_id** (optional)

Type: Integer; Default value: null

To display the given user's videos of the current network using their user ID.

```html
<div id="uservideosList" ng-if="is_create_scope">
  <module-video dom_parent_id="uservideosList" user_id="your_user_id"></module-video>
</div>
```
You may use this given user ID in the template file by `{{video_userId}}`

- **channelname** (optional)

Type: String; Default value: null

To display the given channel's videos of the current network using their slug.

```html
<div id="channelvideosList" ng-if="is_create_scope">
  <module-video dom_parent_id="channelvideosList" channelname="your_channel_slug"></module-video>
</div>
```
You may use this given channel name in the template file by `{{video_channelname}}`

- **channel_id** (optional)

Type: Integer; Default value: null

To display the given channel's videos of the current network using the channel ID.

```html
<div id="channelvideosList" ng-if="is_create_scope">
  <module-video dom_parent_id="channelvideosList" channel_id="your_channel_id"></module-video>
</div>
```
You may use this given channel ID in the template file by `{{video_channelId}}`

- **playlist_id** (optional)

Type: Integer; Default value: null

To display the given playlist's videos of the current network using the playlist ID.

```html
<div id="playlistvideosList" ng-if="is_create_scope">
  <module-video dom_parent_id="playlistvideosList" playlist_id="your_playlist_id"></module-video>
</div>
```
You may use this given playlist ID in the template file by `{{video_playlistId}}`

- **q** (optional)

Type: string; Default value: null

To display the keyword search result. By giving the search term in q value will search the videos from ElasticSearch based on the keyword.

```html
<div id="searchvideosList" ng-if="is_create_scope">
  <module-video dom_parent_id="searchvideosList" q="your_search_term"></module-video>
</div>
```
You may use this given search term in the template file by `{{video_q}}`

- **video_id** (optional)

Type: integer; Default value: null; 

To fetch the video mapped channels, videos in the same network.

```html
<div id="videosList" ng-if="is_create_scope">
  <module-video dom_parent_id="videosList" video_id="your_video_id"></module-video>
</div>
```
The above code will list all the videos of the input video's and all channel videos.

- **type** (optional)

Type: string; Default value: null; 

Options: related

To fetch the related videos of a particular video using the video ID. video_id parameter is must when type = "related"

```html
<div id="videosList" ng-if="is_create_scope">
  <module-video dom_parent_id="videosList" video_id="your_video_id" type="related" ></module-video>
</div>
```
The above code will list all the videos which related to the video_id from ElasticSearch. Here related means input video's name matched videos.

- **genre_id** (optional)

Type: Integer; Default value: null

To display the given category's videos of the current network using the category ID.

```html
<div id="categoryvideosList" ng-if="is_create_scope">
  <module-video dom_parent_id="categoryvideosList" genre_id="your_genre_id"></module-video>
</div>
```
You may use this given genre ID in the template file by `{{video_genreId}}`

- **display_type** (optional)

Type: string; Default value: null
Options: carousel, grid

Display style to list the videos. There are two display types: carousel and grid. If you use carousel using lazyload concept video will load in carousel style. If grid means, videos_listing will contain all videos you can able to create a template as per your design.

```html
<div id="videosList" ng-if="is_create_scope">
  <module-video dom_parent_id="videosList" display_type="carousel" limit="5"></module-video>
</div>
```
The above code will list the 5 videos in carousel style. When click next button next 5 videos will list.

```html
<div id="videosList" ng-if="is_create_scope">
  <module-video dom_parent_id="videosList" display_type="grid" limit="5"></module-video>
</div>
```
The above code will list the 5 videos in grid style. When scroll down the element, the next 5 videos will append with the result.

If you didn't set the parameter means both styles, will display you can switch the style in a template.

You may use this given limit in the template file by `{{video_displayType}}`

- **is_infinite_scroll** (optional)

Type: string; Default value: true

For this parameter you must provide the display_type="grid", means for example if initially only 5 videos are loaded in grid style while scroll the element the next 5 videos will append with the result. If you don't want to append next set of videos then you must set the value of is_infinite_scroll="false"

```html
<div id="videosList" ng-if="is_create_scope">
  <module-video dom_parent_id="videosList" display_type="grid" limit="3" is_infinite_scroll="false"></module-video>
</div>
```
Above code will list the only 3 videos in grid style. 

You may use this given value in the template file by `{{video_isInfiniteScroll}}`

- **infinite_scroll_element** (optional)

Type: string; Default value: body

In grid style video display, while scroll which div the videos need to append. By default, when scrolling the body next set videos will append, You can also use the element Id in this parameter so while scrolling the given element the next set videos will append.

```html
<div id="videosList" ng-if="is_create_scope">
  <module-video dom_parent_id="videosList" display_type="grid" limit="3" infinite_scroll_element="your_element_id"></module-video>
</div>
```
The above code will list the only 3 videos in grid style, while scroll the element your_element_id the next 3 videos will append.

You may use this given value in the template file by `{{video_infiniteScrollElement}}`

- **limit** (optional)

Type: integer; Default value: all

To limit the number of records in each request.

```html
<div id="videosList" ng-if="is_create_scope">
  <module-video dom_parent_id="videosList" limit="5"></module-video>
</div>
```
The above code will list the 5 videos of the current network. You may use this given limit in the template file by `{{video_limit}}`

- **sort** (optional)

Type: string; Default value: latest
Options: latest, popular, most_commented, highest_rate

To sort the videos in result. By default, latest videos will list first.

```html
<div id="videosList" ng-if="is_create_scope">
  <module-video dom_parent_id="videosList" limit="5" sort="popular" title="Top five popular videos" ></module-video>
</div>
```
The above code will list the top 5 popular videos of the current network. You may use this given value in the template file by `{{video_sort}}`

- **filter** (optional)

Type: string; Default value: null
Options: featured, active, inactive, public, syndicate, sponsored, trending, published

To filter the featured, active, inactive, public, syndicate, sponsored, trending, published videos in result. 

```html
<div id="videosList" ng-if="is_create_scope">
  <module-video dom_parent_id="videosList" limit="5" filter="featured" title="Top five featured videos" ></module-video>
</div>
```
The above code will list the top 5 featured videos of the current network. You may use this given filter in the template file by `{{video_filter}}`


- **template_url** (optional)

Type: string; Default value: templates/module_video.html

To design your own template as per your need.

```html
<div id="videosList" ng-if="is_create_scope">
  <module-video dom_parent_id="videosList" template_url="templates/your_new_template_name.html" ></module-video>
</div>
```
The above code will list all videos, you can design the structure of the display as per your desire. You may use this given value in the template file by `{{video_templateUrl}}`


- **title** (optional)

Type: string; Default value: Videos

To change the title of the list as per your desire.

```html
<div id="videosList" ng-if="is_create_scope">
  <module-video dom_parent_id="videosList" title="Popular Videos" ></module-video>
</div>
```
The above code will list all videos with title as "Popular Videos". You may use this given title in the template file by `{{video_title}}`

- **show_sort** (optional)

Type: string; Default value: true

To show the sorting option in the video list. 

```html
<div id="videosList" ng-if="is_create_scope">
  <module-video dom_parent_id="videosList" show_sort="false" ></module-video>
</div>
```
The above code will list all videos without sort option. You may use this given value in the template file by `{{video_showSort}}`

- **horizontal_sort** (optional)

Type: string; Default value: false

To switch the sorting style of the video list with sorting options.

```html
<div id="videosList" ng-if="is_create_scope">
  <module-video dom_parent_id="videosList" horizontal_sort="true" ></module-video>
</div>
```
The above code will list all videos, sorting option in horizontal style. You may use this given value in the template file by `{{video_horizontalSort}}`

- **show_count** (optional)

Type: string; Default value: true

To display the total video count in the template.

```html
<div id="videosList" ng-if="is_create_scope">
  <module-video dom_parent_id="videosList" show_sort="true" ></module-video>
</div>
```
The above code will list all videos, with count at the top. You may use this given value in the template file by `{{video_showCount}}`. The total video count value will be displayed like `{{total_video_count}}`

- **custom_class** (optional)

Type: string; Default value: null

To add any custom class in the same template as per your desire.

```html
<div id="videosList" ng-if="is_create_scope">
  <module-video dom_parent_id="videosList" custom_class="your_custom_classes" ></module-video>
</div>
```

You may use this given value in the template file by `{{custom_class}}`.


## Module Playlist

#### **Syntax**:

```html
<div id="parentId" ng-if="is_create_scope">
  <module-playlist dom_parent_id="parentId" parameters[optional]></module-playlist>
</div>
```
#### **Description**:

To display set of playlist based on your input. The input is passed as parameters. Following parameters are allowed.

#### **Example**:

```html
<div id="parentId" ng-if="is_create_scope">
  <module-playlist dom_parent_id="parentId"></module-playlist>
</div>
```

### Parameters:
- **username** (optional)

Type: String; Default value: null

To display the user playlists of the current network using their username.

```html
<div id="userplaylistsList" ng-if="is_create_scope">
  <module-playlist dom_parent_id="userplaylistsList" username="your_user_name"></module-playlist>
</div>
```
You may use this given username in the template file by `{{playlist_username}}`

- **user_id** (optional)

Type: Integer; Default value: null

To display the given user's playlists of the current network using their user ID.

```html
<div id="userplaylistsList" ng-if="is_create_scope">
  <module-playlist dom_parent_id="userplaylistsList" user_id="your_user_id"></module-playlist>
</div>
```
You may use this given user ID in the template file by `{{playlist_userId}}`

- **channel_slug** (optional)

Type: String; Default value: null

To display the given channel's playlists of the current network using their slug.

```html
<div id="channelplaylistsList" ng-if="is_create_scope">
  <module-playlist dom_parent_id="channelplaylistsList" channel_slug="your_channel_slug"></module-playlist>
</div>
```
You may use this given channel_slug in the template file by `{{playlist_channelSlug}}`

- **channel_id** (optional)

Type: Integer; Default value: null

To display the given channel's playlists of the current network using the channel ID.

```html
<div id="channelplaylistsList" ng-if="is_create_scope">
  <module-playlist dom_parent_id="channelplaylistsList" channel_id="your_channel_id"></module-playlist>
</div>
```
You may use this given channel ID in the template file by `{{playlist_channelId}}`

- **article_id** (optional)

Type: Integer; Default value: null

To display the given article's playlists of the current network using the article ID.

```html
<div id="articleplaylistsList" ng-if="is_create_scope">
  <module-playlist dom_parent_id="articleplaylistsList" article_id="your_article_id"></module-playlist>
</div>
```
You may use this given article ID in the template file by `{{playlist_articleId}}`

- **playlist_id** (optional)

Type: Integer; Default value: null

To remove the current playlist view page ID from playlist list.

```html
<div id="playlistplaylistsList" ng-if="is_create_scope">
  <module-playlist dom_parent_id="playlistplaylistsList" playlist_id="your_playlist_id"></module-playlist>
</div>
```
You may use this given playlist ID in the template file by `{{playlist_playlistId}}`

- **q** (optional)

Type: string; Default value: null

To display the keyword search result. By giving the search term in q value will search the playlists from ElasticSearch based on the keyword.

```html
<div id="searchplaylistsList" ng-if="is_create_scope">
  <module-playlist dom_parent_id="searchplaylistsList" q="your_search_term"></module-playlist>
</div>
```
You may use this given search term in the template file by `{{playlist_q}}`

- **video_id** (optional)

Type: integer; Default value: null; 

To fetch the playlist's mapped videos in the same network.

```html
<div id="playlistsList" ng-if="is_create_scope">
  <module-playlist dom_parent_id="playlistsList" video_id="your_video_id"></module-playlist>
</div>
```
The above code will list all the playlists of the input video ID.

- **type** (optional)

Type: string; Default value: null; 

Options: related

To fetch the related playlists of a particular video using the video ID. video_id parameter is must when type = "related"

```html
<div id="playlistsList" ng-if="is_create_scope">
  <module-playlist dom_parent_id="playlistsList" video_id="your_video_id" type="related" ></module-playlist>
</div>
```
The above code will list all the playlists which related to the video_id from ElasticSearch. Here related means input video's name matched playlists.

- **category_id** (optional)

Type: Integer; Default value: null

To display the given category's playlists of the current network using the category ID.

```html
<div id="categoryplaylistsList" ng-if="is_create_scope">
  <module-playlist dom_parent_id="categoryplaylistsList" category_id="your_category_id"></module-playlist>
</div>
```
You may use this given genre ID in the template file by `{{playlist_categoryId}}`

- **display_type** (optional)

Type: string; Default value: null
Options: carousel, grid

Display style to list the playlists. There are two display types: carousel and grid. If you use carousel using lazyload concept playlist will load in carousel style. If grid means, playlists_listing will contain all playlist you can able to create a template as per your design.

```html
<div id="playlistsList" ng-if="is_create_scope">
  <module-playlist dom_parent_id="playlistsList" display_type="carousel" limit="5"></module-playlist>
</div>
```
The above code will list the 5 playlists in carousel style. When click next button next 5 playlists will list.

```html
<div id="playlistsList" ng-if="is_create_scope">
  <module-playlist dom_parent_id="playlistsList" display_type="grid" limit="5"></module-playlist>
</div>
```
The above code will list the 5 playlists in grid style. When scroll down the element, the next 5 playlists will append with the result.

If you didn't set the parameter means both styles, will display you can switch the style in a template.

You may use this given display type in the template file by `{{playlist_displayType}}`

- **infinite_scroll_element** (optional)

Type: string; Default value: body

In grid style playlist display, while scroll which div the playlists need to append. By default, when scrolling the body next set playlists will append, You can also use the element Id in this parameter so while scrolling the given element the next set playlists will append.

```html
<div id="playlistsList" ng-if="is_create_scope">
  <module-playlist dom_parent_id="playlistsList" display_type="grid" limit="3" infinite_scroll_element="your_element_id"></module-playlist>
</div>
```
The above code will list the only 3 playlists in grid style, while scroll the element your_element_id the next 3 playlists will append.

You may use this given value in the template file by `{{playlist_infiniteScrollElement}}`

- **limit** (optional)

Type: integer; Default value: all

To limit the number of records in each request.

```html
<div id="playlistsList" ng-if="is_create_scope">
  <module-playlist dom_parent_id="playlistsList" limit="5"></module-playlist>
</div>
```
The above code will list the 5 playlists of current networks. You may use this given limit in the template file by `{{playlist_limit}}`

- **sort** (optional)

Type: string; Default value: latest
Options: latest, popular, highest_rate

To sort the playlists in result. By default, latest playlists will list first.

```html
<div id="playlistsList" ng-if="is_create_scope">
  <module-playlist dom_parent_id="playlistsList" limit="5" sort="popular" title="Top five popular playlists" ></module-playlist>
</div>
```
The above code will list the top 5 popular playlists of the current network. You may use this given value in the template file by `{{playlist_sort}}`

- **template_url** (optional)

Type: string; Default value: templates/module_playlist.html

To design your own template as per your need.

```html
<div id="playlistsList" ng-if="is_create_scope">
  <module-playlist dom_parent_id="playlistsList" template_url="templates/your_new_template_name.html" ></module-playlist>
</div>
```
The above code will list all playlist you can design the structure of the display as per your desire.

- **title** (optional)

Type: string; Default value: Playlists

To change the title of the list as per your desire.

```html
<div id="playlistsList" ng-if="is_create_scope">
  <module-playlist dom_parent_id="playlistsList" title="Popular Playlists" ></module-playlist>
</div>
```
The above code will list all playlists with title in above as "Popular Playlists". You may use this given title in the template file by `{{playlist_title}}`

- **show_sort** (optional)

Type: string; Default value: true

To show the sorting option in playlists listing. 

```html
<div id="playlistsList" ng-if="is_create_scope">
  <module-playlist dom_parent_id="playlistsList" show_sort="false" ></module-playlist>
</div>
```
The above code will list all playlists without sort option. You may use this given value in the template file by `{{playlist_showSort}}`

- **show_count** (optional)

Type: string; Default value: true

To display the total playlists count in the template. 

```html
<div id="playlistsList" ng-if="is_create_scope">
  <module-playlist dom_parent_id="playlistsList" show_sort="true" ></module-playlist>
</div>
```
The above code will list all playlists, with count at the top. You may use this given value in the template file by `{{playlist_showCount}}`. The total playlist count value will be displayed like `{{total_playlist_count}}`

## Module Ad

#### **Syntax**:

```html
<div id="parentId" ng-if="is_create_scope">
  <module-ad dom_parent_id="parentId" parameters[optional]></module-ad>
</div>
```
#### **Description**:

 To display google ad using their name in admin side settings ad widget name.

#### **Example**:

```html
<div id="parentId" ng-if="is_create_scope">
  <module-ad dom_parent_id="parentId" name="HOME_WIDGET_1"></module-ad>
</div>
```

### Parameters:
- **name** (optional)

Type: String; Default value: HOME_WIDGET_1

To display the google ad using the settings name.

```html
<div id="adWidget1" ng-if="is_create_scope">
  <module-ad dom_parent_id="adWidget1" name="your_widget_settings_name"></module-ad>
</div>
```
You may use this given name in the template file by `{{ad_name}}`

- **parent_id** (optional)

Type: String; Default value: null

To display the google ad in particular element. Use to replace the parent_id in widget content

```html
<div id="adWidget1" ng-if="is_create_scope">
  <module-ad parent_id="adWidget1"></module-ad>
</div>
```
You may use this given parent ID in the template file by `{{ad_parentId}}`

- **slot_name** (optional)

Type: String; Default value: null

To replace the slot_name in widget content

```html
<div id="adWidget1" ng-if="is_create_scope">
  <module-ad slot_name="your_slot_name"></module-ad>
</div>
```
You may use this given value in the template file by `{{ad_slotName}}`

- **template_url** (optional)

Type: string; Default value: templates/module_ad.html

To design your own template as per your need.

```html
<div id="adsList" ng-if="is_create_scope">
  <module-ad template_url="templates/your_new_template_name.html" ></module-ad>
</div>
```

## Module Article

#### **Syntax**:

```html
<div id="parentId" ng-if="is_create_scope">
  <module-article dom_parent_id="parentId" parameters[optional]></module-article>
</div>
```
#### **Description**:

To display set of articles based on your input. The input is passed as parameters. Following parameters are allowed.

#### **Example**:

```html
<div id="parentId" ng-if="is_create_scope">
  <module-article dom_parent_id="parentId"></module-article>
</div>
```

### Parameters:
- **article_id** (optional)

Type: integer; Default value: null

To fetch and display the article details in article view page.

```html
<div id="articlesList" ng-if="is_create_scope">
  <module-article dom_parent_id="articlesList" article_id="your_article_id"></module-article>
</div>
```
You may use this given article ID in the template file by `{{article_articleId}}`

- **channel_id** (optional)

Type: Integer; Default value: null

To display the given channel's articles of the current network using the channel ID.

```html
<div id="channelArticlesList" ng-if="is_create_scope">
  <module-article dom_parent_id="channelArticlesList" channel_id="your_channel_id"></module-article>
</div>
```
You may use this given channel ID in the template file by `{{article_channelId}}`


- **category_id** (optional)

Type: Integer; Default value: null

To display the given category's articles of the current network using the category ID.

```html
<div id="categoryArticlesList" ng-if="is_create_scope">
  <module-article dom_parent_id="categoryArticlesList" category_id="your_category_id"></module-article>
</div>
```
You may use this given category ID in the template file by `{{article_categoryId}}`

- **limit** (optional)

Type: integer; Default value: all

To limit the number of records in each request.

```html
<div id="articleList" ng-if="is_create_scope">
  <module-article dom_parent_id="articleList" limit="5"></module-article>
</div>
```
The above code will list the 5 articles on current networks. You may use this given limit in the template file by {{article_limit}}



- **template_url** (optional)

Type: string; Default value: templates/module_articles.html

To design your own template as per your need.

```html
<div id="articleList" ng-if="is_create_scope">
  <module-article dom_parent_id="articleList" template_url="templates/your_new_template_name.html" ></module-article>
</div>
```
The above code will list all articles you can design the structure of the display as per your desire.

## Module Beta Splash

#### **Syntax**:

```html

<module-beta-splash parameters[optional]></module-beta-splash>

```
#### **Description**:

To change the template of the bet splash page as you desire.

#### **Example**:

```html
<module-beta-splash ></module-beta-splash>
```

### Parameters:

- **template_url** (optional)

Type: string; Default value: templates/module_beta_splash.html

To design your own template as per your need.

```html
  <module-beta-splash template_url="templates/your_new_template_name.html" ></module-beta-splash>
```
Above code you can design the beta splash as per your desire.

## Module Category

#### **Syntax**:

```html
<div id="parentId" ng-if="is_create_scope">
  <module-category dom_parent_id="parentId" parameters[optional]></module-category>
</div>
```
#### **Description**:

To display set of categories based on your input. The input is passed as parameters. Following parameters are allowed.

#### **Example**:

```html
<div id="categoryList" ng-if="is_create_scope">
  <module-category dom_parent_id="categoryList" parameters[optional]></module-category>
</div>
```

### Parameters:

- **template_url** (optional)

Type: string; Default value: templates/module_category.html

To design your own template as per your need. 

```html
<div id="categoryList" ng-if="is_create_scope">
  <module-category dom_parent_id="categoryList" template_url="templates/your_new_template_name.html" ></module-category>
</div>
```
The above code will list all categories you can design the structure of the display as per your desire.

- **limit** (optional)

Type: integer; Default value: all

To limit the number of records in each request.

```html
<div id="categoriesList" ng-if="is_create_scope">
  <module-category dom_parent_id="categoriesList" limit="5"></module-category>
</div>
```
The above code will list the 5 categories of the current network. You may use this given limit in the template file by `{{category_limit}}`

- **type** (optional)

Type: string; Default value: null
Options: parent, subcategory
To filter the categories based on parent id. If type="parent" all parent categories will list. If type="subcategory" then you must supply the parent_id, based on the parent_id the categories will filter and list. 

```html
<div id="categoriesList" ng-if="is_create_scope">
  <module-category dom_parent_id="categoriesList" type="subcategory" parent_id="your_parent_category_id"></module-category>
</div>
```
The above code will list all the categories of current network with given parent_id. You may use this given type in the template file by `{{category_type}}`

- **parent_id** (optional)

Type: integer; Default value: null
Options: parent, subcategory
To filter and list the categories based on parent id. 

```html
<div id="categoriesList" ng-if="is_create_scope">
  <module-category dom_parent_id="categoriesList" parent_id="your_parent_category_id"></module-category>
</div>
```
The above code will list all the categories of current network with given parent_id. You may use this given parent_id in the template file by `{{category_parentId}}`

- **view** (optional)

Type: string; Default value: null
To differentiate the menu pages. 

```html
<div id="categoriesList" ng-if="is_create_scope">
  <module-category dom_parent_id="categoriesList" view="your_id_text"></module-category>
</div>
```
You may use this given view in the template file by `{{category_view}}`

## Module Content Gliders


#### **Syntax**:

```html
<div id="parentId" ng-if="is_create_scope">
  <module-content-gliders
 dom_parent_id="parentId" parameters[optional]></module-content-gliders>
</div>
```
#### **Description**:

To display set of content gliders based on your input. The input is passed as parameters. Following parameters are allowed.

#### **Example**:

```html
<div id="contentGlidersList" ng-if="is_create_scope">
  <module-content-gliders dom_parent_id="contentGlidersList"></module-content-gliders>
</div>
```

### Parameters:

- **template_url** (optional)

Type: string; Default value: templates/module-content-gliders.html

To design your own template as per your need.

```html
<div id="contentGlidersList" ng-if="is_create_scope">
  <module-content-gliders dom_parent_id="contentGlidersList" template_url="templates/your_new_template_name.html"></module-content-gliders>
</div>
```
The above code will list all content gliders you can design the structure of the display as per your desire.

- **limit** (optional)

Type: integer; Default value: all

To limit the number of records in each request.

```html
<div id="contentGlidersList" ng-if="is_create_scope">
  <module-content-gliders dom_parent_id="contentGlidersList" limit="5"></module-content-gliders>
</div>
```
The above code will list the 5 content gliders of the current network. You may use this given limit in the template file by `{{gliders_limit}}`

## Module Interactive Poll


#### **Syntax**:

```html
<div id="parentId" ng-if="is_create_scope">
  <module-interactive-poll
 dom_parent_id="parentId" parameters[optional]></module-interactive-poll>
</div>
```
#### **Description**:

To display interactive polls based on your input. The input is passed as parameters. Following parameters are allowed.

#### **Example**:

```html
<div id="interactivePollsList" ng-if="is_create_scope">
  <module-interactive-poll
 dom_parent_id="interactivePollsList"></module-interactive-poll>
</div>
```

### Parameters:

- **template_url** (optional)

Type: string; Default value: templates/module-content-gliders.html

To design your own template as per your need.

```html
<div id="interactivePollsList" ng-if="is_create_scope">
  <module-interactive-poll
 dom_parent_id="interactivePollsList" template_url="templates/your_new_template_name.html"></module-interactive-poll>
</div>
```


- **level** (optional)

Type: integer; Default value: all

To display in the proper level of the home page.

```html
<div id="interactivePollsList" ng-if="is_create_scope">
  <module-interactive-poll
 dom_parent_id="interactivePollsList" level="your_home_page_level"></module-interactive-poll>
</div>
```

You may use this given level in the template file by `{{level}}`

- **page** (optional)

Type: integer; Default value: all

To display in proper page's block on the home page.

```html
<div id="interactivePollsList" ng-if="is_create_scope">
  <module-interactive-poll
 dom_parent_id="interactivePollsList" page="your_home_page_offset"></module-interactive-poll>
</div>
```

You may use this given page in the template file by `{{page}}`

## Module Page


#### **Syntax**:

```html
<div id="parentId" ng-if="is_create_scope">
  <module-page
 dom_parent_id="parentId" parameters[optional]></module-page>
</div>
```
#### **Description**:

To fetch and display static pages of the current network.

#### **Example**:

```html
<div id="parentId" ng-if="is_create_scope">
  <module-page dom_parent_id="parentId" ></module-page>
</div>
```

### Parameters:

- **template_url** (optional)

Type: string; Default value: templates/module-pages.html

To design your own template as per your need. 

```html
<div id="parentId" ng-if="is_create_scope">
  <module-page dom_parent_id="parentId"  template_url="templates/your_new_template_name.html"></module-page>
</div>
```
## Module Social Share


#### **Syntax**:

```html
<div id="parentId" ng-if="is_create_scope">
  <module-social-share dom_parent_id="parentId" parameters></module-social-share>
</div>
```
#### **Description**:

To fetch and display social connections of a user, channel or network.

#### **Example**:

```html
<div id="parentId" ng-if="is_create_scope">
  <module-social-share dom_parent_id="parentId" type="your_type" id="your_object_id"></module-social-share>
</div>
```

### Parameters:

- **template_url** (optional)

Type: string; Default value: templates/module_social_share.html

To design your own template as per your need. 

```html
<div id="parentId" ng-if="is_create_scope">
  <module-social-share dom_parent_id="parentId" type="your_type" id="your_object_id" template_url="templates/your_new_template_name.html"></module-social-share>
</div>
```
- **type** (optional)

Type: string; Default value: null
Options: user, network, channel
 
To fetch the particular user/network/channel (type's) connection details 

```html
<div id="parentId" ng-if="is_create_scope">
  <module-social-share dom_parent_id="parentId" type="network" id="your_network_id" ></module-social-share>
</div>
```
The above code will display the given network connection details.

You may use this given id in the template file by `{{ss_current_view_type}}`

- **id** (optional)

Type: string; Default value: null

To fetch the particular user/network/channel connection details using their ID.

```html
<div id="parentId" ng-if="is_create_scope">
  <module-social-share dom_parent_id="parentId" type="user" id="your_user_id" ></module-social-share>
</div>
```
The above code will display the given user's connection details.

You may use this given id in the template file by `{{ss_current_view_id}}`

- **name** (optional)

Type: string; Default value: null

To fetch the particular user/network/channel connection details using their username/name/slug

```html
<div id="parentId" ng-if="is_create_scope">
  <module-social-share dom_parent_id="parentId" type="channel" id="your_channel_slug" ></module-social-share>
</div>
```
The above code will display the given channel's connection details.

You may use this given name in the template file by `{{ss_current_view_name}}`

## Module Mixed Content


#### **Syntax**:

```html
<module-mixed-content></module-mixed-content>
```
#### **Description**:

 To display home page content. No need of any parameters

#### **Example**:

```html
<module-mixed-content></module-mixed-content>
```

## Module User

#### **Syntax**:

```html
<div id="parentId" ng-if="is_create_scope">
  <module-user dom_parent_id="parentId" parameters[optional]></module-user>
</div>
```
#### **Description**:

To display set of users based on your input. The input is passed as parameters. Following parameters are allowed.

#### **Example**:

```html
<div id="parentId" ng-if="is_create_scope">
  <module-user dom_parent_id="parentId"></module-user>
</div>
```

### Parameters:
- **username** (optional)

Type: String; Default value: null

To display the user followed users of the current network using their username.

```html
<div id="usersList" ng-if="is_create_scope">
  <module-user dom_parent_id="usersList" username="your_user_name"></module-user>
</div>
```
Will list all the users who are followed by your input username.
You may use this given username in the template file by `{{user_username}}`

- **template_url** (optional)

Type: string; Default value: templates/module_user.html

To design your own template as per your need.

```html
<div id="usersList" ng-if="is_create_scope">
  <module-user dom_parent_id="usersList" template_url="templates/your_new_template_name.html" ></module-user>
</div>
```
The above code will list all users you can design the structure of the display as per your desire.

## Module Channel

#### **Syntax**:

```html
<div id="parentId" ng-if="is_create_scope">
  <module-channel dom_parent_id="parentId" parameters[optional]></module-channel>
</div>
```
#### **Description**:

To display set of channels based on your input. The input is passed as parameters. Following parameters are allowed.

#### **Example**:

```html
<div id="parentId" ng-if="is_create_scope">
  <module-channel dom_parent_id="parentId"></module-channel>
</div>
```

### Parameters:

- **username** (optional)

Type: String; Default value: null

To display the user's followed channels of the current network using their username.

```html
<div id="userchannelsList" ng-if="is_create_scope">
  <module-channel dom_parent_id="userchannelsList" username="your_user_name"></module-channel>
</div>
```
You may use this given username in the template file by `{{channel_username}}`

- **user_id** (optional)

Type: Integer; Default value: null

To display the given user's followed channels of the current network using their user ID.

```html
<div id="userchannelsList" ng-if="is_create_scope">
  <module-channel dom_parent_id="userchannelsList" user_id="your_user_id"></module-channel>
</div>
```
You may use this given user ID in the template file by `{{channel_userId}}`

- **genre_id** (optional)

Type: Integer; Default value: null

To display the given category's channels of the current network using the category ID.

```html
<div id="categorychannelsList" ng-if="is_create_scope">
  <module-channel dom_parent_id="categorychannelsList" genre_id="your_genre_id"></module-channel>
</div>
```
You may use this given genre ID in the template file by `{{channel_genreId}}`

- **q** (optional)

Type: string; Default value: null

To display the keyword search result. By giving the search term in q value will search the channels from ElasticSearch based on the keyword.

```html
<div id="searchchannelsList" ng-if="is_create_scope">
  <module-video dom_parent_id="searchchannelsList" q="your_search_term"></module-video>
</div>
```
You may use this given search term in the template file by `{{channel_q}}`

- **template_url** (optional)

Type: string; Default value: templates/module_channel.html

To design you own template as per your need. 

```html
<div id="channelsList" ng-if="is_create_scope">
  <module-channel dom_parent_id="channelsList" template_url="templates/your_new_template_name.html" ></module-channel>
</div>
```
The above code will list all channels you can design the structure of display as per you desire.

- **limit** (optional)

Type: integer; Default value: all

To limit the number of records in each request.

```html
<div id="channelsList" ng-if="is_create_scope">
  <module-channel dom_parent_id="channelsList" limit="5" ></module-channel>
</div>
```
Above code will list the 5 channels of current network.
You may use this given limit in the template file by `{{channel_limit}}`

- **page** (optional)

Type: integer; Default value: all

To fetch the particular page of record. If page parameter is used then you must provide limit parameter.

```html
<div id="channelsList" ng-if="is_create_scope">
  <module-channel dom_parent_id="channelsList" limit="5" page="3"></module-channel>
</div>
```
Above code will list the 3rd set of channels of current network. For example if total 30 records, then it will return 11th record to 15th record.
You may use this given page in template file by `{{channel_page}}`

## Slider split up directive

If some case we need to split the response to display in slider. For example we have 9 items want to run in slider by spliting it into 3 set. To acheieve this case we have one directive named `grid` use as attribute with parameter `break` and `source`.

For example:
I have one json with length 9 as object name as `videos`. Need to split it up into 3 array with 3 sub array. Means {0,1,2,3,4,5,6,7,8} will result as  {0 => {0,1,2}, 1=> {3,4,5}, 2=> {6,7,8}}

To get this result use the directive as follows

<div grid break="3" source="videos" template_url="templates/your_template_name.html"></div>

Here
`break` is break count to split the object . For example if break=2 then the result will like 
{0,1,2,3,4,5,6,7,8} will result as {0 => {0,1}, 1=> {2,3}, 2=>{4,5}, 3=> {6,7}, 4=>{8}} 

`source` is the object which we want to split

`template_url` is optional. Default URL `templates/module_split_grid.html` in that we can use the splitted object as given below

``` html
<ul class="item" ng-repeat="row in data">
	<li class="inner_class" ng-repeat="video in row">
	</li>
</ul>
```
So now the `ul` will loop 3 three times inside that `li` will loop 3 times and it will look like below
``` html
<ul class="item">
	<li class="inner_class">
	</li>
	<li class="inner_class">
	</li>
	<li class="inner_class">
	</li>
</ul>
<ul class="item">
	<li class="inner_class">
	</li>
	<li class="inner_class">
	</li>
	<li class="inner_class">
	</li>
</ul>
<ul class="item">
	<li class="inner_class">
	</li>
	<li class="inner_class">
	</li>
	<li class="inner_class">
	</li>
</ul>
```

## Upload Theme 

To upload the theme, move to themes menu in general tab of admin side, and click upload theme button to upload your new theme. Once upload it will redirect to the theme listing page.

URL: [http://gtvdev.com/ag-admin/#!/admin/themes/upload](http://gtvdev.com/ag-admin/#!/admin/themes/upload)

## Theme Actions 

Admin can able to perform following actions:
1. Activate
2. Deactivate
3. Preview
4. Re-upload

**Activate**

Admin can activate the theme by network wise or MDN wise. If the admin activate the theme for network means the particular network theme will affect. If the admin activate the theme for MDN means networks under the particular MDN will affect except those network that already have active theme.
 
**Deactivate**

Admin can deactivate the theme of the network / MDN at any time. Once the theme deactivated, the default GTV site theme will apply for the network.

**Preview**

Admin can preview the theme before activate for a network. 

**Re-upload**

Admin can able to re-upload the theme if they changed anything in theme files.