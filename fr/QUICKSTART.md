---
title: Guide de démarrage rapide pour déployer la VM et se connecter
lang: fr
---
# Guide de démarrage rapide pour déployer la VM et se connecter

[Accueil de la documentation](README.md) · [English version](../QUICKSTART.md)

## Prérequis

- Un abonnement Azure et l’autorisation de créer une machine virtuelle (VM) à partir du plan « Standard (single node) ».
- Deux noms de domaine complets (FQDN) **distincts**, l’un pour l’interface du personnel et l’autre pour l’interface publique, que vous pouvez faire pointer vers l’adresse IP publique de la VM.
- Une adresse courriel de contact pour les avis de Let's Encrypt concernant les certificats.
- Un moyen d’accéder à la VM avec des droits d’administration. L’image est fournie **sans règle entrante pour SSH**. Utilisez une méthode approuvée et à accès restreint, comme Azure Run Command ou une règle temporaire limitée à votre adresse IP.

## Déploiement

1. Créez la VM à partir de l’offre en sélectionnant la taille `Standard_D2s_v4` et conservez le disque de données de 256 Gio.
2. Autorisez le trafic TCP entrant sur les ports **80** et **443**. Le port 80 est nécessaire à l’émission des certificats.
3. Fournissez les paramètres HTTPS via cloud-init dans le fichier `/etc/archivesspace/https-production.json`.

   ```json
   {
     "staff_domain": "staff.example.org",
     "public_domain": "archives.example.org",
     "acme_email": "admin@example.org"
   }
   ```

   Les trois champs sont obligatoires et les deux noms de domaine doivent être distincts.
4. Faites pointer les deux noms de domaine vers l’adresse IP publique de la VM.

## Premier démarrage

Au premier démarrage, le service initialise la base de données et l’index de recherche, puis vérifie l’interface du personnel, l’interface publique et l’interface OAI-PMH. Attendez la fin de l’initialisation. Vous pouvez vérifier l’état du service avec la commande suivante.

```bash
systemctl status archivesspace-firstboot.service
```

En cas d’échec, consultez le journal avec `journalctl -u archivesspace-firstboot.service`, puis exécutez les commandes suivantes.

```bash
systemctl reset-failed archivesspace-firstboot.service
systemctl start archivesspace-firstboot.service
```

La relance s’effectue sans reformater le disque de données ni régénérer les secrets existants.

## Connexion et sécurisation du compte administrateur

1. Sur la VM, lisez le mot de passe administrateur initial dans le fichier `/root/archivesspace-initial-admin-password` en tant qu’utilisateur `root`. Ne copiez jamais ce mot de passe dans une demande d’assistance, dans un journal ou dans les arguments d’une commande.
2. Ouvrez `https://<staff_domain>/` et connectez-vous avec le compte administrateur.
3. Modifiez le mot de passe dans l’interface du personnel, vérifiez que le nouveau mot de passe fonctionne, puis supprimez le fichier contenant le mot de passe initial.
4. Ouvrez `https://<public_domain>/` pour afficher l’interface publique.

## Vérifications

- [ ] Le service de premier démarrage s’est terminé avec succès.
- [ ] Les deux adresses HTTPS présentent un certificat de confiance.
- [ ] Le mot de passe administrateur a été modifié et le fichier initial a été supprimé.

## Références

- [Documentation d’ArchivesSpace](https://docs.archivesspace.org/)
- [Assistance](SUPPORT.md)
