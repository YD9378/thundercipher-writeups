# Write-up : SecureTech Staff Directory – ThunderCipher

## 1. Présentation du challenge

- **Plateforme :** ThunderCipher
- **Challenge :** SecureTech Staff Directory
- **Catégorie :** Web Security / Information Disclosure
- **Difficulté :** À compléter

L'objectif de ce laboratoire était d'identifier une ancienne page de répertoire du personnel qui avait été retirée du menu de navigation du portail SecureTech, mais qui pouvait potentiellement être toujours accessible.

## 2. Environnement de travail

- Kali Linux
- VMware Workstation Pro
- OpenVPN
- cURL

## 3. Connexion au laboratoire

Après avoir téléchargé le fichier de configuration VPN fourni par ThunderCipher, j'ai établi une connexion avec OpenVPN :

```bash
sudo openvpn --config /mnt/hgfs/thundercipher-vpn.ovpn
```

Une fois la connexion établie, j'ai vérifié la présence de l'interface VPN :

```bash
ip -br a
```

L'interface `tun0` était active avec l'adresse IP `10.8.0.45`.

J'ai ensuite vérifié le routage vers la machine cible :

```bash
ip route get 192.168.5.18
```

La route indiquait que le trafic passait bien par l'interface VPN.

## 4. Reconnaissance et analyse Web

J'ai commencé par vérifier la connectivité avec la machine cible :

```bash
ping -c 4 192.168.5.18
```

Les quatre paquets ont reçu une réponse, sans perte.

J'ai ensuite interrogé le serveur Web avec cURL :

```bash
curl -v http://192.168.5.18/
```

L'analyse du code HTML de la page d'accueil a révélé un commentaire intéressant :

```html
<!-- TODO: remove old directory before prod launch -->
<!-- <a href="/staff-directory">Staff Directory</a> -->
```

Cette découverte indiquait qu'une ancienne page appelée `staff-directory` avait été retirée du menu, sans nécessairement avoir été supprimée du serveur.

## 5. Vérification de la ressource

Pour vérifier si cette page était encore accessible, j'ai exécuté :

```bash
curl -i http://192.168.5.18/staff-directory
```

Le serveur a retourné :

```http
HTTP/1.1 200 OK
```

La réponse contenait effectivement une page intitulée « Internal Staff Directory (Archived) », avec un tableau présentant des informations sur plusieurs employés.

La page était donc toujours accessible directement, sans authentification, malgré le retrait de son lien dans la navigation.

## 6. Analyse de sécurité

Cette situation illustre une exposition d'informations (*Information Disclosure*).

Le retrait d'un lien dans une interface Web ne constitue pas une mesure de sécurité suffisante. Une ressource qui doit être protégée doit faire l'objet de contrôles d'accès côté serveur.

Cette faiblesse peut exposer des informations internes à des utilisateurs non autorisés.

## 7. Recommandations

- Supprimer les anciennes ressources qui ne sont plus nécessaires.
- Mettre en place des mécanismes d'authentification et d'autorisation.
- Éviter l'exposition publique des informations internes.
- Effectuer régulièrement des audits de sécurité sur les ressources Web accessibles.
- Vérifier que les pages sensibles ne sont pas accessibles directement par leur URL.

## 8. Conclusion

Ce laboratoire m'a permis de mettre en pratique les bases de la reconnaissance Web, l'analyse du code HTML et l'utilisation de cURL.

J'ai surtout retenu qu'une ressource masquée dans une interface n'est pas nécessairement inaccessible côté serveur.

## 9. Flag obtenu

À l'issue de l'analyse de la page `/staff-directory`, le flag suivant a été découvert :

```text
ThunderCipher{h1dd3n_1n_pl41n_s1ght}
```

**Challenge résolu !**
