# Magasin de rustOS

Applications pour rustOS, un système mobile en Rust pour la Nexus 7 (2012).

- `catalogue` : liste signée, lue par l'écran Magasin de la tablette ;
- `*.app` : applications, chacune avec sa propre signature ;
- `fr.rustos.systeme-*.app` : rustOS lui-même, mis à jour de la même façon ;
- `cle.pub` : clé publique qui les a signées.

Une tablette n'installe que ce qui est signé par une clé qu'elle connaît déjà : modifier un fichier ici ne suffit pas à lui faire
installer autre chose. Une version publiée ne change plus.

Le Navigateur bloque les publicités et les traqueurs d'après un choix tiré de [EasyList, EasyPrivacy et EasyList Cookie
List](https://easylist.to), de The EasyList authors, sous licence [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/deed.fr).
