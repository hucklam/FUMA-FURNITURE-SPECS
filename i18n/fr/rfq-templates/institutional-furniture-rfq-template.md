# Modèle de demande de devis (RFQ) pour mobilier institutionnel (FF&E pour écoles, bureaux et hôtels)

Une demande de devis prête à l'emploi pour du mobilier de projet sourcé auprès d'un fabricant. À utiliser avec le [modèle de BOQ](boq-template.csv). L'objectif est de rendre chaque devis comparable : même périmètre, mêmes matériaux, mêmes normes, même emballage et mêmes hypothèses de livraison.

> Remplacez tout le texte entre `[crochets]`. Supprimez les sections qui ne s'appliquent pas. Ce modèle est une aide à l'achat, pas un contrat.

---

## Partie A — En-tête de la RFQ

| Champ | À compléter par l'acheteur |
| --- | --- |
| Référence de la RFQ | [RFQ-AAAA-NNN] |
| Date d'émission | [AAAA-MM-JJ] |
| Date limite de remise des devis | [AAAA-MM-JJ] |
| Acheteur / organisation | [Nom] |
| Nom du projet | [Nom du projet] |
| Type de projet | [École / Université / Bureau / Hôtel / Hôpital / Bâtiment public / Autre] |
| Localisation du projet (pays, ville) | [Pays, ville] |
| Adresse de livraison / port de destination | [Adresse ou port] |
| Incoterm demandé | [EXW / FOB / CIF / DAP / DDP] — lieu désigné : [lieu] |
| Date de livraison ou de mise en place requise | [AAAA-MM-JJ] |
| Devise demandée | [USD / EUR / GBP / autre] |
| Durée de validité du devis demandée | [p. ex. 60 jours] |
| Personne de contact | [Nom, e-mail, téléphone] |

---

## Partie B — Périmètre du projet

1. **Résumé du périmètre :** [Brève description : nombre de chambres, de salles de classe, de postes de travail, de clés, etc.]
2. **Documents joints :** [ ] BOQ  [ ] Plans  [ ] Plans d'implantation du mobilier  [ ] Nuancier de finitions  [ ] Photos de référence  [ ] Cahier des charges d'appel d'offres  [ ] Autre : [ ]
3. **Articles inclus :** [référence de la liste de mobilier, p. ex. lignes 1 à 45 du BOQ]
4. **Articles exclus :** [p. ex. matelas, accessoires non fixés, installation]
5. **Installation :** [ ] Non incluse  [ ] Incluse, par [partie]  [ ] À chiffrer séparément
6. **Chambre témoin requise :** [ ] Oui  [ ] Non — si oui, chambres : [ ] et échéance : [ ]
7. **Échantillons requis :** [ ] Échantillons de finition  [ ] Échantillons de tissu  [ ] Échantillons de ferrures  [ ] Échantillon de produit complet

---

## Partie C — Exigences techniques

À compléter par ligne du BOQ lorsque c'est possible ; utilisez cette section pour les valeurs par défaut à l'échelle du projet.

| Exigence | Valeur par défaut du projet | Remarques |
| --- | --- | --- |
| Tolérance dimensionnelle | [p. ex. ±2 mm sur les dimensions hors tout, ±1 mm sur l'épaisseur des panneaux] | À préciser par type de produit si différent |
| Support / âme | [Panneau de particules / MDF / contreplaqué], classe [ ] | Indiquer la classe et la classe d'émission |
| Surface | [HPL / MFC / placage / peinture], épaisseur [ ] | Voir le [guide des panneaux et finitions](../materials-and-standards/boards-finishes-and-compliance.md) |
| Chant | [ABS / PVC], chants apparents [2,0 mm], chants cachés [0,5 mm] | Indiquer le profil |
| Structure métallique | Acier laminé à froid, épaisseur de paroi par composant [ ] mm, section de tube [ ] | À préciser par composant |
| Finition métallique | Peinture poudre, minimum [ ] µm, brouillard salin [ ] h selon ISO 9227 | Les sites côtiers ou humides peuvent exiger davantage |
| Ferrures | [Marque ou qualité], charnières [ ], coulisses [ ], serrures [ ] | Indiquer la marque ou une qualité équivalente |
| Tissu de revêtement | Composition [ ], abrasion [ ] cycles Martindale, norme au feu [ ] | Joindre la référence du tissu |
| Mousse | Densité [ ] kg/m³, norme au feu [ ] | |
| Conformité en matière d'émissions | [TSCA Title VI / CARB P2 / REACH de l'UE, annexe XVII, entrée 77 / limite d'émission fixée par le projet / autre] | Dépend du marché de destination |
| Réaction au feu / inflammabilité | [TB 117-2013 / BS 5852 Crib 5 / EN 1021-1/-2 / niveau de risque BS 7176 / autre] | Indiquer la norme et la source d'inflammation |
| Norme de performance | [ANSI/BIFMA X5.x / EN 1729 / EN 527 / EN 16139 / autre] | Préciser si un rapport d'essai est exigé |
| Références de couleur / finition | [Codes de finition, RAL, NCS, références d'échantillons] | |
| Étiquetage | [Numéro de pièce, code article, code projet sur chaque carton] | |

---

## Partie D — Données spécifiques au secteur

### D1. École et université

- Tranche d'âge ou plage de taille par salle de classe ; marques de taille EN 1729 le cas échéant : [ ]
- Mobilier fixe ou mobile : [ ]
- Exigences d'empilage ou de mobilité : [ ]
- Fenêtre de livraison par rapport au calendrier scolaire : [ ]
- Internat : lit superposé ou lit simple, taille du matelas, exigences de garde-corps et d'échelle (p. ex. EN 747) : [ ]
- Bibliothèque : charge par étagère, exigences de chariots à livres : [ ]
- Laboratoire / formation : résistance chimique, gestion des câbles, modules d'alimentation : [ ]

### D2. Bureau

- Type et dimensions des postes de travail, exigences d'écrans / panneaux : [ ]
- Gestion des câbles et accès alimentation / données : [ ]
- Bureaux assis-debout : plage de hauteur, type de moteur, capacité de charge : [ ]
- Exigences relatives aux sièges : fonctions de réglage, roulettes adaptées au type de sol, norme (p. ex. ANSI/BIFMA X5.1, EN 1335) : [ ]
- Tables de réunion et de conférence : dimensions, forme, modules d'alimentation, panneaux de fond : [ ]

### D3. FF&E hôtelier

- Types de chambres et nombre de clés par type de chambre : [ ]
- Liste des meubles de chambre : lit, tête de lit, table de chevet, bureau, armoire, porte-bagages, meuble minibar : [ ]
- Interface avec les travaux de second œuvre : têtes de lit murales, armoires encastrées, tolérances par rapport aux dimensions du site : [ ]
- Normes de la marque ou de l'exploitant (le cas échéant) : [ ]
- Espaces communs : hall, restaurant, salles de réunion : [ ]
- Exigences en matière de sécurité incendie de l'exploitant ou des autorités locales : [ ]

---

## Partie E — Qualité, inspection et documentation

| Élément | Exigence de l'acheteur |
| --- | --- |
| Échantillon approuvé avant production en série | [ ] Exigé |
| Plans d'exécution à approuver | [ ] Exigés, sous [ ] jours après commande |
| Niveau d'inspection | [p. ex. ISO 2859-1, niveau général II, AQL 2,5 majeur / 4,0 mineur, critique non accepté] |
| Inspection par un tiers | [ ] Inspecteur désigné par l'acheteur autorisé avant expédition |
| Rapports d'essai exigés | [Liste des normes] |
| Enregistrements de contrôle qualité de l'usine | [ ] Photos, [ ] listes de contrôle, [ ] registres des non-conformités |
| Garantie | [p. ex. nombre d'années, périmètre] |

---

## Partie F — Emballage, étiquetage et logistique

| Élément | Exigence de l'acheteur |
| --- | --- |
| Méthode d'emballage | [KD en colis plat / assemblé / mixte] |
| Protection des cartons | [Protections d'angles, mousse, barrière anti-humidité, palettisation] |
| Référence d'essai de chute / de transport | [p. ex. approche ISTA 3A, si exigée] |
| Étiquettes des cartons | [Projet, bâtiment, étage, numéro de pièce, code article, quantité, marques de manutention] |
| Format de la liste de colisage | [Par pièce / par article / par conteneur] |
| Type de conteneur | [20GP / 40GP / 40HQ / LCL] |
| Fumigation / ISPM 15 pour les emballages en bois | [ ] Exigé pour la destination |
| Documents d'exportation | [Facture commerciale, liste de colisage, connaissement, certificat d'origine, autre] |

---

## Partie G — Conditions commerciales demandées

- Prix unitaire par ligne du BOQ et prix total : exigés
- Détail des prix si demandé : [produit / emballage / transport terrestre / fret maritime]
- Conditions de paiement proposées par le fournisseur : [ ]
- Délai de production après approbation de l'échantillon : [ ]
- Pièces de rechange : [p. ex. pourcentage des ferrures ou unités de rechange]
- Procédure de service après-vente et de remplacement : [ ]

---

## 12 spécifications obligatoires pour éviter la réduction silencieuse des spécifications

Éléments souvent laissés vagues dans les demandes, ce qui permet de proposer et de livrer des produits visuellement similaires mais de qualité inférieure. Rédigez chacun sous forme d'exigence mesurable.

| # | Spécification obligatoire | Ce qu'il faut écrire | Ce qui peut mal tourner si on l'omet |
| --- | --- | --- | --- |
| 1 | **Dimensions hors tout et tolérances** | L × P × H en mm, avec tolérances | Des produits conformes aux plans mais pas au site, ou des dimensions réduites proposées pour baisser le coût |
| 2 | **Type et classe de support** | Panneau de particules / MDF / contreplaqué, classe, densité le cas échéant | Un panneau de plus faible densité, avec une tenue des vis et une durabilité moindres |
| 3 | **Épaisseur du support** | Épaisseur en mm pour plateaux, côtés, étagères, fonds, fonds de tiroir | Des panneaux plus fins qui fléchissent ou se desserrent avec le temps |
| 4 | **Type et épaisseur de surface** | HPL / MFC / placage, épaisseur de surface le cas échéant | Du mélaminé substitué au HPL sur les plateaux très sollicités |
| 5 | **Classe d'émission** | TSCA Title VI / CARB P2 / REACH de l'UE, annexe XVII, entrée 77, ou une limite d'émission fixée par le projet, selon les exigences de la destination | Des panneaux à émissions plus élevées utilisés sans documentation |
| 6 | **Matériau et épaisseur du chant** | ABS / PVC, 1,0 mm ou 2,0 mm sur les chants apparents, profil | Des chants fins qui s'écaillent, des âmes exposées, un gonflement à l'humidité |
| 7 | **Épaisseur de paroi et section de la structure acier** | Épaisseur de paroi en mm par composant et dimensions de section du tube | Des tubes plus fins, des structures plus légères, un ballant sous charge |
| 8 | **Finition métallique et protection contre la corrosion** | Épaisseur de peinture poudre, prétraitement, heures de brouillard salin | Un revêtement trop fin, de la rouille en milieu humide ou côtier |
| 9 | **Marque ou qualité des ferrures** | Marque de charnière, coulisse, serrure ou qualité équivalente, fermeture amortie si exigée, capacité de charge | Une ferrures de qualité médiocre qui tombe en panne prématurément |
| 10 | **Spécification du revêtement et de la mousse** | Composition du tissu, cycles d'abrasion, densité de la mousse, norme au feu | Un tissu moins résistant à l'abrasion, une mousse moins dense, une conformité au feu manquante |
| 11 | **Normes de performance et de réaction au feu avec preuves d'essai** | Norme nommée (p. ex. ANSI/BIFMA X5.5, EN 1729-2, BS 5852) et indication si un rapport est exigé | Des déclarations de conformité sans rapports d'essai sur la construction réelle |
| 12 | **Méthode d'emballage et protection** | KD ou assemblé, protection des angles, barrière anti-humidité, étiquettes par pièce | Des dommages en transit, des cartons mélangés, un tri lent sur site |

---

## Liste de contrôle pour la comparaison des devis

À utiliser pour comparer les devis ligne par ligne.

| Point de contrôle | Fournisseur A | Fournisseur B | Fournisseur C |
| --- | --- | --- | --- |
| Toutes les lignes du BOQ sont chiffrées | | | |
| Dimensions et tolérances conformes | | | |
| Type, classe et épaisseur du support indiqués | | | |
| Type et épaisseur de surface indiqués | | | |
| Chant indiqué | | | |
| Épaisseur de l'acier par composant indiquée | | | |
| Marque / qualité des ferrures indiquée | | | |
| Conformité émissions et incendie indiquée avec documents | | | |
| Méthode d'emballage indiquée | | | |
| Incoterm et lieu désigné conformes à la RFQ | | | |
| Délai après approbation indiqué | | | |
| Exclusions listées | | | |
| Hypothèses listées | | | |

Un prix inférieur qui laisse les spécifications non précisées n'est pas comparable tant que les éléments manquants n'ont pas été clarifiés.

---

## Version e-mail courte de la RFQ

```text
Objet : RFQ [référence RFQ] – Mobilier [type de projet] – [localisation du projet]

Bonjour,

Nous sollicitons un devis pour du mobilier destiné à [nom du projet], un projet de type [type de projet] à [ville, pays].

Pièces jointes : [BOQ / plans / nuancier de finitions / images de référence]
Quantités : [nombre de pièces / nombre de clés / unités]
Destination et Incoterm : [port ou adresse], [Incoterm]
Livraison requise : [date ou fenêtre]

Merci de chiffrer chaque ligne du BOQ en précisant : dimensions, type et épaisseur du support, surface et chant, épaisseur de paroi de l'acier pour les pièces métalliques, qualité des ferrures, normes de conformité, méthode d'emballage, délai après approbation de l'échantillon et exclusions.

Merci également de confirmer si des rapports d'essai sont disponibles pour [normes exigées].

Cordialement,
[Nom]
[Société]
```
