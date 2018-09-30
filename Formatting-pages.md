There are various ways to create a nice and clean page in the gallery. Here is all the default features, inspired by Markdown & HTML : 

* Titles : `[h1]Title here[/h1]`
* Sub-category titles : `[h2]Title here[/h2]`
* Italic text : `[i]Italic text here[/i]`
* Paragraph : `[p]Text of the paragraph here.` _Note : Every text **should** be placed in a paragraph, except titles._
* Line break : `[br]`
* Large space (Paragraph-like) : `[tab]`
* Image : `![Description of the image](URL)` *Note : You can replace the `!` by a `?` and the image will be shown in the header, useful to choose images shown in embeds.*
* Quote : `[quote]Text of the quote[author]Author of the quote[/author][/quote]`

**Special formatting - Infobox :**

* The data in the infobox is placed between `[ib]Data of the infobox here...[/ib]`
* You can use in infoboxes the [h1] tag and add images. Both normal images and "header" images works.
* There is a special infobox data formatting : `[ibd]Title/name|Data of the information[/ibd]`

A normal infobox could looks like this : 
```
[ib]
   [h1]Main title[/h1]
   ![Description of the image](URL)
   [h1]Diverse data[/h1]
   [ibd]Age|24 years old[/ibd]
   [ibd]Birthplace|The moon[/ibd]
   [ibd]Eyes color|Red[/ibd]
[/ib]
```