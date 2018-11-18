Il y a plusieurs moyens de faire une belle page dans la galerie. Vous pouvez voir ici les fonctionnalités par défaut, inspiré par le Markdown & HTML : 

* Titres : `[h1]Title here[/h1]` (Vous pouvez désigner un niveau inférieur en remplaçant 1 par 2)
* Italique : `[i]Italic text here[/i]`
* Image : `![Description of the image](URL)` *Note : Vous pouvez rempalcez `!` par un `?` et l'image sera considérée comme la plus importante. Utile pour avoir des previews des pages.*
* Citations : `[quote]Texte de la citation[author]Auteur[/author][/quote]`

**Format special - Infobox :**

* Les informations d'une infobox doivent être placé entre `[ib]Informations de l'infobox ici[/ib]`
* Vous pouvez utiliser dans les infobox les tags [h1] et ajouter des images. Les images normales et "header" marchent toutes les deux.
* Il y a un format spécial pour l'infobox `[ibd]Titre/nom|Information[/ibd]`

Une infobox normale pourrait ressembler à ça : 
```
[ib]
   [h1]Titre[/h1]
   ![Description de l'image](URL)
   [h1]Informations diverses[/h1]
   [ibd]Âge|24 ans[/ibd]
   [ibd]Lieu de naissance|La lune[/ibd]
   [ibd]Couleur des yeux|Rouge[/ibd]
[/ib]
```