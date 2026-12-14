# EximoreMC — distribution du launcher

Ce dépôt héberge ce que le launcher Rustbound télécharge pour le serveur EximoreMC : le manifeste signé, et
(dans les **Releases**) la build d'[Horizon](https://github.com/horizon-rust/horizon), les mods et le pack de ressources.

| Quoi | Où |
| --- | --- |
| Manifeste | `https://eximoremc.github.io/manifest.json` |
| Signature | `https://eximoremc.github.io/manifest.json.sig` |
| Build, mods, pack | onglet **Releases** de ce dépôt |

## Vérifier la clé

Le manifeste est signé (Ed25519). Avant d'autoriser le code du serveur, Rustbound affiche l'empreinte de la clé :
elle doit être exactement celle-ci.

- **Empreinte :** `8623-b052-937d-3334`
- **Clé publique :** `XAIDTtE3T7TSKi1s2g+AlHU4f8d6USHEMbYMHvE9u34=`

Si l'empreinte affichée est différente, **refuse** et préviens-nous.

## Code source

La build d'Horizon hébergée ici vient de [horizon-rust/horizon](https://github.com/horizon-rust/horizon)
(LGPL-3.0-ou-plus). Chaque release de build indique le commit d'Horizon dont elle est issue : son code source est à cette adresse.

Rien de secret n'est stocké dans ce dépôt : il est public, et les fichiers de jeu sont téléchargeables par tous.
