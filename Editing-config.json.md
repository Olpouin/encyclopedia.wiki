**This page is outdated**

To make everything easier, I decided to create config.json, where a good part of everything that is seen is editable here.
I recommend that you install everything, prepare the database and then see what is changed by `config.json`.

Let's start to see all the things that this file changes. First, we have the database. I'll not explain it here, you can go to the [The database](https://github.com/Olpouin/gallery/wiki/The-database) page of the wiki.
* **Types**

Types is made for the main "groups". Every of these main group have a 1-letter code (in the database & the URL) and a name. You can give a real name to each 1-letter code groups that will show in the navigation. 
* **General** 
Just like the name suggests, general configuration here. 

`language` is to choose the language of the page. Mostly just used for search engine so it will know in which language is your website.

`path` is the path leading to where you placed the gallery. For example, on `https://example.com/pages/gallery/`, the path is `/pages/gallery`.

`sidenav_title` allows to change the text on the top of the navigation menu.
* **head-content** 
Content of the head tag of your website.

`title` is the text displayed as the title of the tab of your page. (Basically changes `<title>YOU CONFIGURED TEXT</title>`)

`site_name` is the name of your website. It will show that name if people link your website on social medias.
* **Homepage** 
Configurations of the homepage of the website.

`top_description` is the short description on the homepage.

`box-default_image` is the image that will display the random boxes of the homepage if there's no images found in the page.

`box-top_message` is the message at the top of the boxes. You can show how many pages there are on the wiki with the text `[$TOTALPAGES]`.