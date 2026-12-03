---
title: Guide de démarrage rapide pour déployer la VM et se connecter
lang: fr
---
# Guide de démarrage rapide pour déployer la VM et se connecter

[Accueil de la documentation](README.md) · [English version](../QUICKSTART.md)

> **État de validation :** La configuration ci-dessous a été testée sur une VM issue de l'image Azure Compute Gallery, et non sur une VM déployée depuis une préversion Marketplace. Le parcours Marketplace, notamment la fourniture du réseau et des paramètres cloud-init, reste à valider. Ne considérez pas ce guide comme une procédure de déploiement Marketplace validée.

## Prérequis

- Un abonnement Azure, les autorisations et les quotas régionaux nécessaires à la VM, au réseau et aux disques. La taille testée est `Standard_D2s_v4` ; conservez le disque de données inclus de 256 Gio au LUN 0.
- Deux noms de domaine complets distincts et résolubles publiquement : l'un pour le personnel et l'autre pour l'interface publique. Le montage testé utilise une carte réseau avec deux configurations IP privées, chacune associée à une IP publique statique et à un nom DNS.
- Les deux adresses IP privées et la longueur de préfixe du sous-réseau effectivement attribuées à la carte. Vérifiez au préalable la fonctionnalité multi-IP de l'abonnement, les quotas et les prérequis réseau.
- Une adresse courriel pour les avis de certificat Let's Encrypt et un accès sortant au DNS et au service ACME.
- Un accès administratif approuvé et restreint, par exemple Azure Run Command. Le déploiement testé ne crée aucune règle SSH entrante. Si SSH est nécessaire, faites autoriser et limiter cet accès séparément.

La VM, les disques, les IP publiques et le trafic peuvent entraîner des frais Azure.

## Préparer le réseau et la configuration du premier démarrage

1. Préparez la carte réseau, les configurations IP privées, les IP publiques et les noms DNS avant le premier démarrage. Faites pointer chaque nom vers son IP publique correspondante. Vérifiez la résolution DNS publique et le routage.
2. Autorisez le trafic TCP entrant sur le port **80** pour le défi HTTP-01 et les redirections, y compris lors des renouvellements futurs. Limitez le port TCP **443** aux réseaux qui doivent accéder aux interfaces ; la configuration testée le restreint à la source de test. Appliquez les règles de sécurité réseau appropriées et vérifiez l'accès aux deux points d'entrée.
3. Fournissez les **données personnalisées cloud-init à la création de la VM**. Remplacez tous les paramètres entre chevrons par les valeurs réelles ; la longueur du préfixe est un entier sans guillemets. Ne placez aucun mot de passe, clé ou autre secret dans les données personnalisées.

   ```yaml
   #cloud-config
   write_files:
     - path: /etc/archivesspace/https-production.json
       owner: root:root
       permissions: '0640'
       content: |
         {"staff_domain":"<staff-fqdn>","public_domain":"<public-fqdn>","acme_email":"<acme-email>"}
     - path: /etc/archivesspace/network.json
       owner: root:root
       permissions: '0640'
       content: |
         {"primary_private_ip":"<primary-ip>","secondary_private_ip":"<secondary-ip>","prefix_length":<prefix-length>}
   ```

Le fichier HTTPS doit contenir exactement les trois champs indiqués, avec deux noms de domaine distincts. Le fichier réseau décrit les adresses IPv4 privées principale et secondaire existantes de la carte, dans le même sous-réseau ; il ne crée ni configurations de carte Azure ni IP publiques. L'invité l'utilise pour configurer l'adresse secondaire. Cette topologie à deux IP est celle qui a été testée, et non une exigence générale de Microsoft ; les autres topologies et les options de déploiement Marketplace restent à valider.

## Premier démarrage et HTTPS

La réussite du provisionnement Azure ne signifie pas qu'ArchivesSpace ou HTTPS est prêt. Laissez le temps à la base de données et à l'index de recherche de s'initialiser, aux vérifications applicatives de se terminer et au certificat d'être émis. Depuis la VM, avec votre accès administratif approuvé, inspectez les deux services :

```bash
sudo systemctl status archivesspace-firstboot.service
sudo systemctl status archivesspace-certbot.service
sudo systemctl status certbot.timer
```

Vérifiez que l'initialisation et l'émission du certificat ont réussi, puis testez les deux adresses HTTPS depuis un client autorisé. Après un redémarrage, le service de premier démarrage peut être ignoré parce que l'initialisation est déjà terminée ; consultez son journal et le marqueur `/srv/archivesspace-data/archivesspace/.initialized` pour interpréter son état.

En cas d'échec, consultez le journal pertinent sans divulguer de secrets :

```bash
sudo journalctl -u archivesspace-firstboot.service
sudo journalctl -u archivesspace-certbot.service
```

Vérifiez, selon le cas, le montage du disque, la configuration fournie, le DNS, l'accès HTTP-01 et la connectivité sortante. Corrigez la cause avant de réessayer. Ne relancez pas aveuglément le premier démarrage après son succès : son script est supprimé une fois l'initialisation terminée. Si l'émission du certificat a échoué, après correction de la cause, réinitialisez l'état d'échec et démarrez `archivesspace-certbot.service`, puis vérifiez les deux accès HTTPS et le timer de renouvellement.

## Connexion et sécurisation du compte administrateur

1. Sur la nouvelle VM, utilisez un accès root approuvé pour lire `/root/archivesspace-initial-admin-password`. Le mot de passe est généré pour cette VM. Ne le copiez pas dans les données personnalisées, arguments de commande, captures, journaux ou demandes d'assistance.
2. Ouvrez `https://<staff-fqdn>/` et connectez-vous avec le compte administrateur initial d'ArchivesSpace.
3. Modifiez le mot de passe dans l'interface du personnel, vérifiez la nouvelle connexion et supprimez seulement ensuite le fichier contenant le mot de passe initial.
4. Ouvrez `https://<public-fqdn>/` et vérifiez l'interface publique. Utilisez des données fictives pour tout premier enregistrement de test.

## Vérifications

- [ ] Le premier démarrage est terminé et le disque de données est monté.
- [ ] Les deux noms HTTPS se résolvent correctement et présentent un certificat de confiance.
- [ ] `certbot.timer` est actif et le port TCP 80 reste accessible pour le renouvellement.
- [ ] Le mot de passe administrateur a été modifié et vérifié, puis le fichier initial a été supprimé.

## Références

- [Documentation d'ArchivesSpace](https://docs.archivesspace.org/)
- [Assistance](SUPPORT.md)
