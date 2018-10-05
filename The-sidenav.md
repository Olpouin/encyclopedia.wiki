The sidenav is a navigation through all the page at the left of the pages.

It can looks like this :

![The sidenav](https://i.imgur.com/bMKk7OW.png)
How does that sidenav works ? It's actually easy.

![The sidenav with informations](https://i.imgur.com/RodNGWb.png)
The name of the different beasts are in `name` in the table.

You can configure the name of the different `type` in `config.json`. To add a page into a certain `type`, you can just change to value of the column `type` in the database into the wanted 1-letter code. I wanted to create different large groups like this because some pages can have the same name without being the same type, like for example "Singapore" can be placed in a "countries" type and a "places" type, which is possible because the URLs would be different : the first would be `example.com/c/Singapore` and the second `example.com/p/Singapore`.

`groupe` is just to separate everything into different groups and not having just a giant list of pages not organized. It's is totally cosmetic and have no practical purpose. Can be changed for every pages in the database in `groupe` column?