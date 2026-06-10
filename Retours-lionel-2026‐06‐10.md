# Remarques générales

La recherche textuelle des toponymes:
* du mal à trouver le bassin de Champagney avec Haiku Claude => _à regarder_
* il ne trouve pas "Les Bas Pays" quand je lui demande de chercher "Bas Pays" => _on ne fera pas mieux que l'autocomplétion pour le moment_  
* _TODO: Voir si on pourrait faire mieux avec https://cartes.gouv.fr/aide/fr/guides-utilisateur/utiliser-les-services-de-la-geoplateforme/geocodage/ plutôt qu'avec autocomplete ?_
* _TODO: Voir si on pourrait rafiner simplement avec autocomplete et les poiType ?_

L'accès aux géométries (il ne les trouve pas tout de suite pour les cimetières, et pas du tout pour le PPRI du Loing)
* Dans quel département est le cimetière le plus proche de Levroux => _Ca marche au pif à 5km ... mais si on en avait deux ca marcherait pas_
* _TODO: Order by distance ? Avoir un ponctuel qui représente la géométrie + fonction de calcul de distance ? Renvoyer distance à la géométrie de recherche comme sur urbanisme ?_

Il a du mal à trouver les types WFS pertinents (zone_d_habitation vs lieu_dit_non_habite, plan_d_eau vs bassin_versant)
* bassin de Champagney, il avait cherché des bassins versants avec Haiku Claude
* quartier le bas pays, il s'est paumé dans les types avec Haiku Claude
* La requête amusante `A quel fleuve est relié 47.687659, 6.720838 ?`
* _TODO: tuer les ERP, ..._
* _TODO: toujours plus de mtd (distance, surface de la géométrie, etc) dans les réponses_

Il serait peut-être utile d'intégrer d'autres bases de données ? Je pense à la BAN, mais je ne sais pas ce qui est prévu. 
* _TODO: Complètement pour rajouter d'autres bases de données_

Par ailleurs j'ai eu plusieurs problèmes de timeout en tentant d'accéder à des PLU (-> https://github.com/ignfab/geocontext/issues/44)
* _TODO: Retry logic ?_

# Requêtes

* "Quel est le bâtiment de plus de 30m le plus proche de moi" ?
  * _Encore la notion de distance_
  * _Le plus proche de moi, récupération position par l'assistant IA et hop ca le passe_

* "Combien y a-t-il de bâtiment administratif dans la ville de Paris ?"
  * _Il faudrait trouver la bonne requête à faire par un humain d'abord_
  * _La base des ERP est toujours un problème_

* "Quelle est la distance entre Paris et Rouen"
  * _Pas de tool pour calculer une distance point à point_
  * _Pas de tool pour calculer une distance entre géométries_

* "Quelle est le nom et l'adresse du bâtiment à 48.842726, 2.434685 ?"
  * _Geocodage inverse https://github.com/ignfab/geocontext/issues/135_

* "Quel est le plus grand parc de Rouen ?"
  * _Ou trouver les parcs urbains dans la BDTOPO_
  * _Toujours le sujet des métadonnées à rajouter_

* "A quel endroit la A7 intersecte-t-elle l'Ouvèze ?"
  * _L'A7 est un `complexe`_
  * _Qui dit intersection dit jointure => non supporté par le WFS (?)_

* "Qu'y a-t-il au point 47.687659, 6.720838 ?"
  * _Reverse geocoding_

* "Quelles sont les villes de France qui ont un quartier qui s'appelle Les Bas Pays ?"
  * _Ca ne marche pas effectivement_


* "Quel est le meilleur endroit pour implanter une usine solaire à Trémons"
  * _A revoir_

* "Dans quel département est le cimetière le plus proche de Levroux ?"
  * _le plus proche => order by distance => faut des mtd_

* "Quelle proportion de la ville de Montargis est menacée en cas de crue de +1m du Loing ?"
  *_il trouve le plan de prévention des risques d'inondation du Loing qui classe 491 polygones par niveau de risque, mais il n'arrive pas à obtenir leurs géométries pour calculer la surface totale à risque_

