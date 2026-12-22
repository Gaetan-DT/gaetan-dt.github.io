---
title: Kakeru — Politique de confidentialité
---

# Kakeru — Politique de confidentialité

*Dernière mise à jour : 22 décembre 2026* · [English version](privacy)

Kakeru (« l'application ») t'apprend à écrire les kanji japonais. Elle est publiée par
Gaëtan De Toffoli EI, développeur indépendant (« nous »). Cette politique explique quelles données
l'application traite, pourquoi, et les choix dont tu disposes.

Contact : **gaetandetoffoli@gmail.com**

## En bref

- Tu peux utiliser l'application sans compte. Ta progression reste alors sur ton appareil.
- Si tu crées un compte, ta progression et quelques paramètres sont sauvegardés dans le cloud pour
  que tu les retrouves sur tes autres appareils. Tu peux les supprimer à tout moment.
- La version gratuite affiche des publicités. Les publicités, les statistiques d'utilisation et les
  rapports de plantage utilisent des services de Google.
- Dans l'EEE, au Royaume-Uni et en Suisse, aucune publicité n'est demandée avant ta réponse au
  formulaire de consentement, les statistiques d'utilisation ne sont collectées que si tu acceptes,
  et tu peux changer d'avis à tout moment.
- Les achats sont entièrement gérés par Google Play.

## Ce qui reste sur ton appareil

Sans compte, ta progression, les kanji que tu as marqués comme déjà connus, ton nom dans
l'application et tes paramètres sont enregistrés uniquement sur ton appareil. Les réglages du rappel
et le niveau JLPT sélectionné y restent toujours, même avec un compte.

Si la sauvegarde Android est activée sur ton compte Google, Android peut inclure les données de
l'application dans la sauvegarde de ton appareil, sous le contrôle de Google.

## Ton compte et la sauvegarde dans le cloud (facultatif)

Le compte utilise Firebase Authentication et Cloud Firestore, deux services de Google. Nous
enregistrons :

- **tes informations de connexion** : ton adresse e-mail, et un mot de passe si tu en as choisi un
  (il est géré par Firebase et nous ne le voyons jamais), ou le profil de base de ton compte Google
  (nom, adresse e-mail, photo de profil) si tu te connectes avec Google. Firebase enregistre aussi
  des adresses IP et des informations techniques sur l'appareil, pour la sécurité ;
- **ton profil** : le nom que tu as choisi dans l'application, ton objectif quotidien et ton réglage
  de précision du tracé ;
- **ta progression** : pour chaque kanji, son niveau, les réussites, les échecs et les dates de
  révision, ainsi que la liste des kanji que tu as marqués comme déjà connus.

Nous utilisons ces données uniquement pour te connecter, sauvegarder ta progression et la
synchroniser entre tes appareils.

### Supprimer ton compte et tes données

- **Dans l'application** : **Paramètres → Supprimer le compte** supprime ton compte et toutes ses
  données dans le cloud. La progression enregistrée sur ton appareil est conservée, pour que tu
  puisses continuer sans compte.
- **Effacer le profil**, aussi dans les Paramètres, supprime ta progression et tes paramètres de
  l'appareil et du cloud, mais garde ton compte, vide.
- **Sans l'application** : écris à **gaetandetoffoli@gmail.com** depuis l'adresse e-mail de ton
  compte, avec l'objet « Supprimer mon compte Kakeru ». Nous supprimerons le compte et ses données
  sous 30 jours. Détails : [Supprimer ton compte](delete-account-fr).

## Données traitées par des services tiers

L'application utilise des services fournis par Google, qui traitent les données selon leurs propres
règles : [Règles de confidentialité de Google](https://policies.google.com/privacy?hl=fr) et
[Comment Google utilise les informations des applications qui utilisent ses
services](https://policies.google.com/technologies/partner-sites?hl=fr).

### Publicité (Google AdMob)

La version gratuite affiche des bannières et, de temps en temps, une publicité en plein écran. AdMob
peut collecter l'identifiant publicitaire de ton appareil, ton adresse IP, des informations sur
l'appareil et l'application, et tes interactions avec les publicités, pour les afficher, les
mesurer, limiter leur répétition et prévenir la fraude. Selon ton consentement, les publicités
peuvent être personnalisées ou non. Les partenaires publicitaires qui peuvent recevoir ces données
sont listés dans le formulaire de consentement. Tout achat dans l'application supprime toutes les
publicités.

### Consentement (Google User Messaging Platform)

Dans l'EEE, au Royaume-Uni et en Suisse, un formulaire de consentement s'affiche avant toute demande
de publicité. Il utilise le Transparency & Consent Framework de l'IAB et détermine aussi si les
statistiques d'utilisation sont collectées : elles ne le sont que si tu acceptes que des
informations soient enregistrées et lues sur ton appareil. Tu peux revoir ou modifier tes choix à
tout moment dans **Paramètres → Gérer mes choix de confidentialité** ; un changement s'applique
immédiatement. Le formulaire ne t'est pas présenté si tu as fait un achat (il n'y a plus de
publicités à afficher) : les statistiques restent alors désactivées, sauf si tu les avais déjà
acceptées ou si tu les acceptes à cet endroit.

### Statistiques d'utilisation (Google Analytics pour Firebase)

Dans l'EEE, au Royaume-Uni et en Suisse, uniquement avec ton consentement (voir ci-dessus). Pour
comprendre comment l'application est utilisée et l'améliorer, nous collectons des événements
d'utilisation : écrans consultés, étapes de l'introduction, leçons et révisions commencées,
terminées ou abandonnées (score et durée), kanji tracés et acceptation ou non du tracé, problèmes de
tracé que tu signales, paramètres modifiés, rappels affichés et ouverts, ouverture de l'écran
d'achat, et achats commencés, terminés ou annulés. Nous enregistrons aussi ton objectif quotidien,
si le rappel est activé, si un compte est connecté et un nombre approximatif de kanji appris.

Ces événements ne contiennent jamais ton nom, ton adresse e-mail ni l'identifiant de ton compte.
Firebase ajoute un identifiant d'instance de l'application, l'identifiant publicitaire lorsqu'il est
disponible, et des informations de base sur l'appareil (modèle, version du système, pays déduit de
l'adresse IP).

### Rapports de plantage (Firebase Crashlytics)

Lorsque l'application plante ou rencontre une erreur inattendue, un rapport est envoyé avec des
détails techniques (trace d'exécution, modèle de l'appareil, version du système, version de
l'application, identifiant d'installation). Nous l'utilisons uniquement pour corriger les bugs.

### Paramètres à distance (Firebase Remote Config)

L'application télécharge quelques réglages depuis Firebase (par exemple la fréquence des publicités
en plein écran). Cela utilise un identifiant d'installation.

### Achats (Google Play Billing)

Les niveaux JLPT et le pack complet sont des achats uniques traités par Google Play. Nous ne voyons
jamais tes informations de paiement. L'application reçoit seulement la confirmation de ce que tu
possèdes, pour débloquer le contenu sur tes appareils.

## Notifications

Si tu actives le rappel quotidien, l'application programme une notification locale sur ton appareil.

## Commentaires

« Envoyer des commentaires », dans les Paramètres, ouvre ta propre application e-mail avec un
message qui contient la version de l'application, le modèle de ton appareil et ta version d'Android.
Rien n'est envoyé tant que tu n'envoies pas cet e-mail. Nous l'utilisons uniquement pour te répondre
et améliorer l'application.

## Bases légales (EEE, Royaume-Uni, Suisse)

- Publicités et statistiques d'utilisation : ton consentement, que tu peux retirer à tout moment.
- Compte, sauvegarde dans le cloud et achats : exécution du contrat avec toi.
- Rapports de plantage, paramètres à distance et réponses à tes messages : notre intérêt légitime à
  fournir une application qui fonctionne et à l'améliorer.

## Où les données sont traitées

Google peut traiter ces données hors de ton pays, notamment aux États-Unis. Il s'appuie sur les
garanties décrites dans ses
[cadres de transfert de données](https://policies.google.com/privacy/frameworks?hl=fr).

## Sécurité

Les données sont chiffrées pendant leur transfert entre l'application et les services de Google, et
Google chiffre les données du cloud qu'il stocke. Si une violation de données touche tes données
personnelles, nous t'en informerons, ainsi que les autorités, comme la loi l'exige.

## Communication exigée par la loi

Nous ne partageons tes données avec personne d'autre que les services décrits sur cette page et les
partenaires publicitaires de Google, sauf si la loi ou une demande valable d'une autorité l'exige.

## Durée de conservation

- Les données sur ton appareil y restent jusqu'à ce que tu effaces ton profil, effaces les données de
  l'application ou la désinstalles.
- Les données du compte et du cloud sont conservées jusqu'à ce que tu les supprimes. Google peut
  avoir besoin de 180 jours au maximum pour retirer complètement les informations de connexion de ses
  systèmes.
- Google conserve les statistiques jusqu'à 14 mois et les rapports de plantage jusqu'à 90 jours. Les
  données publicitaires sont conservées selon les règles de Google.

## Tes droits

Selon ton lieu de résidence (par exemple dans l'EEE, au Royaume-Uni ou en Californie), tu peux avoir
le droit d'accéder à tes données, de les corriger, de les supprimer, de les recevoir, de t'opposer à
leur traitement, de retirer ton consentement et de déposer une réclamation auprès de ton autorité de
protection des données (en France : la CNIL). Écris à **gaetandetoffoli@gmail.com** et nous
t'aiderons, y compris pour les demandes auprès de Google. Exercer ces droits ne change jamais la
façon dont l'application te traite. Pour réinitialiser l'identifiant publicitaire ou refuser les
publicités personnalisées, utilise les paramètres Google de ton appareil.

## Enfants

L'application ne s'adresse pas aux enfants de moins de 13 ans et ne collecte pas sciemment de
données les concernant. Si tu n'as pas l'âge de consentir seul dans ton pays (15 ans en France),
demande à un parent ou à ton représentant légal avant de répondre au formulaire de consentement ou
de créer un compte. Un parent qui pense qu'un enfant nous a transmis des données peut nous écrire et
nous les supprimerons.

## Modifications

Si cette politique change, nous mettrons à jour cette page et sa date. Les changements importants
seront aussi mentionnés dans les notes de version de l'application. Les versions précédentes sont
disponibles sur demande.
