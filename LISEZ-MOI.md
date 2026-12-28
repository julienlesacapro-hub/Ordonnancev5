# LeSacAOrdo

© 2026 LESACA Julien — Tous droits réservés.

_Ordonnances & Courriers — SMHEP_

Application web installable (PWA) pour produire des ordonnances et des courriers
confraternels sur papier à en-tête SMHEP / HNIA Sainte-Anne, et les exporter en PDF.

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `index.html` | L'application entière : interface, référentiels, mise en page A4, logos et signature encodés dans le fichier. |
| `manifest.webmanifest` | Décrit l'application au système : nom, icônes, couleurs, mode autonome. |
| `sw.js` | Service worker : enregistre l'application sur l'appareil pour un fonctionnement hors connexion. |
| `icon-192.png`, `icon-512.png` | Icônes standard. |
| `icon-maskable.png` | Icône adaptée aux masques Android (ronde, carrée, goutte…). |
| `icon-180.png` | Icône pour l'écran d'accueil iOS. |
| `logo-lesacaordo.png` | Logo LeSacAOrdo en haute définition (1024 × 1024). |
| `lib/html2canvas.min.js`, `lib/jspdf.umd.min.js` | Bibliothèques (licence MIT) qui fabriquent le PDF dans l'application, avec son nom de fichier. |

Les huit fichiers et le dossier `lib` doivent rester **dans le même répertoire**. Ne pas les renommer :
`manifest.webmanifest` et `sw.js` sont appelés par leur nom.

## Pourquoi un hébergement est indispensable

Une application installable exige une origine sécurisée : `https://` ou `localhost`.
Ouvert depuis la mémoire du téléphone (`file://`), `index.html` reste parfaitement
fonctionnel, mais le navigateur refuse d'enregistrer le service worker et ne propose
donc **ni installation, ni icône autonome, ni dictée intégrée**.

Un hébergement est également ce qui permet les mises à jour : vous remplacez le fichier
en ligne, l'application installée se met à jour toute seule.

## Mise en ligne — GitHub Pages (gratuit, ~10 minutes)

1. Créez un compte sur `github.com`, puis un dépôt : **New repository**.
   Nom au choix (par exemple `ordonnances`), visibilité **Public**, puis **Create**.
2. Sur la page du dépôt : **Add file → Upload files**. Glissez les huit fichiers
   ci-dessus et le dossier `lib` **en une seule fois** (pas le dossier parent : les
   fichiers doivent se trouver à la racine, `lib` comme sous-dossier). Validez par
   **Commit changes**.
3. Onglet **Settings → Pages**. Sous *Build and deployment*, choisissez
   *Deploy from a branch*, branche **main**, dossier **/ (root)**, puis **Save**.
4. Attendez une à deux minutes, rechargez la page : GitHub affiche l'adresse publique,
   de la forme `https://votre-compte.github.io/ordonnances/`.

Le dépôt étant public, n'y déposez jamais de donnée de patient. L'application ne
transmet rien : tout est calculé dans le navigateur, et rien n'est enregistré en dehors
de l'appareil.

## Installation sur le téléphone

1. Ouvrez l'adresse `https://…` dans **Chrome** sur Android.
2. Le bouton **Installer l'application** apparaît en bas du formulaire, section
   *Application*. À défaut : menu **⋮ → Installer l'application** ou
   **Ajouter à l'écran d'accueil**.
3. L'icône rejoint l'écran d'accueil et s'ouvre en plein écran, sans barre d'adresse.

Sur iPhone, Safari : **Partager → Sur l'écran d'accueil**. iOS n'expose pas de bouton
d'installation dans la page.

Après la première ouverture, l'application fonctionne **hors connexion**.

## Enregistrer en PDF

Le bouton **PDF** puis **Enregistrer le PDF** fabrique le document dans l'application
et l'enregistre dans *Téléchargements* sous le nom
`aaaammjj_type_NOM_Prenom.pdf` (type : `ordonnance`, `courrier`, `certificat` ou
`attestation` ; date du document). Le bouton **Partager le PDF…** permet ensuite de
l'envoyer vers une autre application.

Le PDF contient une image de chaque page (environ 290 ppp) : le texte n'y est pas
sélectionnable. Pour imprimer, ou pour l'ordonnancier sécurisé pré-imprimé, utilisez
**Imprimer** dans la même fenêtre : c'est l'ancienne voie, par la fenêtre d'impression.

## Modèles de médicaments : remplissage guidé

Touchez un modèle (Paracétamol, Antibiotique, Attelle…) : la ligne est ajoutée à
l'ordonnance et un encadré **À compléter** propose un champ par élément manquant (nom et
dosage, nombre de comprimés, nombre de prises, durée, type d'attelle…), avec des
suggestions en un toucher pour les durées, nombres et types. La ligne se met à jour en
direct ; un élément vide apparaît « …… ». **Terminé** ferme l'encadré ; modifier la
ligne à la main la détache du modèle. Aucune molécule ni posologie n'est suggérée pour
les champs « nom et dosage ».

## Ordonnance de soins infirmiers

Cochez **Soins infirmiers** dans « Ordonnances à produire », puis choisissez un acte
(pansements, ablation de fils, injections, perfusion, prélèvement, surveillance
glycémique, pilulier, contention, surveillance clinique).

- Un encadré **À compléter** présente un champ par élément manquant (localisation,
  produit, jour post-opératoire…), avec des suggestions en un toucher. Le texte de la
  prescription se met à jour en direct ; ce qui reste vide apparaît « …… » sur
  l'ordonnance, et l'encadré indique combien d'éléments manquent.
- **Fréquence** et **Durée** se remplissent d'un toucher sur une suggestion, ou au clavier.
- Modifier directement le texte de la prescription détache le modèle : le texte saisi
  prime et l'encadré disparaît.
- Mentions « domicile », « dimanches et jours fériés » et « à renouveler », et indication.
Le produit à injecter ou à perfuser se prescrit aussi sur l'ordonnance médicamenteuse.

## Retoucher le document à la main

Dans l'aperçu, **✎ Retoucher le document** rend tout le texte de la page modifiable :
identité du patient, date, prescription, signature, mais aussi l'en-tête (colonne
latérale, bloc DCSSA de l'en-tête sobre) et le pied de page.

- Les retouches valent pour le document en cours : elles sont reprises dans le PDF et
  à l'impression. Tant qu'elles sont actives, les changements du formulaire ne sont plus
  appliqués à l'aperçu. **Annuler les retouches** revient au texte du formulaire.
- Le nom du fichier PDF reste calculé à partir du formulaire (nom, prénom, date).
- **Enregistrer l'en-tête** conserve sur l'appareil la colonne latérale, le pied de
  page et le bloc DCSSA tels qu'ils sont retouchés : ils servent alors pour toutes les
  ordonnances et tous les courriers suivants. **En-tête d'origine** (dans l'aperçu ou
  dans la section Signataire) supprime cette personnalisation.

## Mes prescriptions (mémorisées sur l'appareil)

- **Mémoriser** : touchez ☆ à côté d'une ligne de médicament ou de biologie, ou
  « ☆ Mémoriser » sur un examen d'imagerie, sous la prescription de kinésithérapie ou
  sous celle de soins infirmiers. Donnez-lui un nom. Le commentaire est conservé avec la
  prescription : commentaire de la ligne pour un médicament, indication pour l'imagerie,
  la kinésithérapie et les soins infirmiers (avec le délai, le nombre de séances et le
  rythme, ou la fréquence et la durée).
- **Réutiliser** : dans chaque section (médicaments, imagerie, biologie,
  kinésithérapie, soins infirmiers), le menu déroulant **☆ Mes prescriptions** liste les
  prescriptions mémorisées de ce type ; en choisir une l'ajoute aussitôt à l'ordonnance.
- **Gérer** : en fin de formulaire, la section *Mes prescriptions* propose un menu
  regroupant toutes les prescriptions, avec leur détail, **Ajouter à l'ordonnance** et
  **Supprimer**.
- **Partager avec un autre appareil** : **Exporter** produit un fichier
  `aaaammjj_prescriptions_LeSacAOrdo.json` (partage ou Téléchargements). Sur l'autre
  appareil : **Importer**, puis choisir ce fichier. Les prescriptions déjà présentes ne
  sont pas dupliquées.

Les prescriptions sont enregistrées dans le stockage du navigateur de l'appareil : elles
disparaissent si l'on efface les données du site ou désinstalle l'application. Exportez
régulièrement pour en garder une copie. Ne mémorisez aucune donnée de patient.

## Ordonnance sécurisée

La case *Ordonnance sécurisée* de la section « Prescription médicamenteuse » adapte la
rédaction aux règles françaises applicables aux stupéfiants et assimilés : titre dédié,
sexe et date de naissance du patient, taille et poids si nécessaire, numéro
d'ordonnancier, durée maximale, mention du chevauchement, et carré indiquant le nombre
de médicaments prescrits en toutes lettres. Le bouton **Écrire en toutes lettres**
convertit les lignes cochées — « OXYCODONE 5 mg : 1 comprimé toutes les 12 heures »
devient « OXYCODONE cinq milligrammes : un comprimé toutes les douze heures ».
Relisez systématiquement : la conversion est automatique.

**Ce que l'application ne peut pas faire.** Le support lui-même est réglementé : papier
filigrané blanc naturel sans azurant optique, mentions pré-imprimées en bleu,
numérotation de lot, carré en micro-lettres. Il provient d'un imprimeur agréé et ne peut
pas être produit par une imprimante. Deux usages sont donc possibles :

- **Sans ordonnancier** : le document imprimé sert de brouillon de rédaction ou de copie
  pour le dossier. Il n'a pas la valeur d'une ordonnance sécurisée.
- **Sur ordonnancier pré-imprimé** : cochez *Impression sur ordonnancier sécurisé
  pré-imprimé*. L'en-tête et le pied sont masqués et le texte descend du décalage indiqué
  (45 mm par défaut). **Faites un essai sur une feuille blanche superposée à votre
  ordonnancier avant le premier usage réel** et ajustez le décalage : je n'ai aucun moyen
  de connaître la géométrie exacte de votre carnet. Le nombre de médicaments est alors
  imprimé en clair, à reporter à la main dans le carré pré-imprimé.

## Signataires

Deux signataires : le Médecin Principal Julien LESACA et le Docteur Émilie PELANNE,
chacun avec sa signature numérisée. Le numéro RPPS est attaché au signataire et n'est
plus modifiable depuis le formulaire ; pour le corriger, éditez le tableau
`SIGNATAIRES` dans `index.html`.

Le Docteur PELANNE n'appartenant pas au SMHEP, la sélectionner bascule automatiquement
la mise en page sur *Sans en-tête de service*. Le document conserve alors la mention de
la Direction Centrale du Service de Santé des Armées, le numéro FINESS et son
code-barres. La colonne du service, lorsqu'elle est affichée, continue de lister le chef
de service et ses adjoints : c'est l'en-tête officiel du SMHEP, distinct de la liste des
signataires.

## Certificats et attestations

Dans l'onglet *Courriers*, le sélecteur **Type de document** propose le courrier
confraternel, le certificat médical et l'attestation médicale. Le document se compose
alors ainsi : titre centré, formule « Je soussigné(e), <nom>, <qualité>, RPPS <numéro>,
certifie / atteste … », constatations, mentions de fin, puis « Fait à <lieu>, le
<date> » et signature. L'accord au féminin est automatique selon le signataire.

Onze tournures sont pré-enregistrées : constatations, coups et blessures avec ITT, non
contre-indication au sport, contre-indication temporaire, dispense d'EPS, reprise,
aptitude à la plongée, transport aérien, présence en consultation, suivi médical, remise
de documents. Toutes restent modifiables.

Les formulations respectent la règle de fond : le médecin n'atteste que ce qu'il a
personnellement constaté, les faits rapportés par le patient étant introduits par
« qui déclare ». **L'arrêt de travail et le certificat de décès relèvent de formulaires
dédiés et ne sont pas produits par cette application.** La durée d'incapacité totale de
travail au sens pénal a des conséquences judiciaires directes : elle reste entièrement
votre appréciation.

## Imagerie

Chaque examen ajouté forme une carte : l'examen lui-même, son **indication propre** avec
les amorces cliquables, et son **délai propre**. Une ordonnance distincte est produite
par carte — prescrire une échographie et un scanner donne deux ordonnances, chacune ne
portant que son examen et son indication.

Le délai choisi sous la liste s'applique aux examens ajoutés ensuite ; il reste
modifiable carte par carte. La case *Regrouper tous les examens sur une seule ordonnance*
rétablit le fonctionnement précédent : un seul document, chaque indication imprimée en
retrait sous son examen.

## Saisie des dates

Les dates se tapent au clavier au format **JJ/MM/AAAA** ; les barres obliques
s'insèrent toutes seules. Le bouton calendrier à droite du champ reste disponible et
alimente le même champ.

La date de naissance est facultative : laissée vide, elle n'apparaît sur aucun document.
Une date incomplète ou inexistante — 31/02 par exemple — est signalée sous le champ et
n'est pas imprimée non plus : mieux vaut aucune date qu'une date fausse sur une
ordonnance. L'âge n'est calculé que sur une date complète et valide.

## Export PDF

Bouton **PDF** → *Ouvrir l'impression*. Dans la fenêtre Android :

- Destination : **Enregistrer au format PDF**
- Format **A4**, marges **Aucune**
- Cocher **Graphiques d'arrière-plan** (sans quoi le filet bleu et le code-barres
  disparaissent)

Si la fenêtre d'impression ne s'ouvre pas depuis l'application autonome, utilisez le
bouton de secours *afficher dans le navigateur* proposé dans la même boîte de dialogue,
puis imprimez depuis Chrome.

## Dictée vocale

Deux voies, dans cet ordre de fiabilité :

1. **Le micro du clavier Gboard**, dans n'importe quel champ. Fonctionne hors connexion
   et ne dépend pas de l'application.
2. **Les boutons 🎙 intégrés**, qui gèrent la ponctuation dictée (« virgule », « point »,
   « deux points », « à la ligne », « nouveau paragraphe »). Sur Chrome, cette
   reconnaissance passe par un serveur distant : elle **ne fonctionne pas hors
   connexion** et demande l'autorisation du microphone.

## Publier une mise à jour

1. Modifiez `index.html`.
2. Dans `sw.js`, incrémentez la ligne `const VERSION = 'lesacaordo-v15';` → `'lesacaordo-v16'`.
   Sans ce changement, les appareils continueront de servir l'ancienne copie enregistrée.
3. Remplacez les deux fichiers sur GitHub.

À la prochaine ouverture avec du réseau, un bandeau jaune propose la mise à jour.

## Responsabilité

Les modèles de prescription sont des trames de rédaction, sans posologie pré-remplie.
Le contenu clinique, les doses et les indications relèvent entièrement du prescripteur
qui signe le document.
