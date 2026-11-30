# Rendez-vous de fin de mois — 30 octobre 2026 (lancé le 11 novembre)

Consigne : vérifier la compatibilité avec la dernière version de WordPress, faire
l'assurance qualité en local, préparer la publication pour qu'Alexandre n'ait
qu'un « oui » à donner. Rien ne part en ligne sans son accord.

## État de départ (relevé le 11 novembre)

- En ligne : v1.2.2, « Tested up to: 7.1 » (WordPress.org l'affiche comme 7.1.4).
- WordPress stable : 7.1.4. En préparation : 7.2 bêta 5 (RC1 le 17 novembre,
  sortie prévue le 8 décembre, d'après make.wordpress.org/core/7-2/).
- Elementor 4.4.0, WooCommerce 11.3.0, Plugin Check 2.2.0. Elementor Pro :
  seule la 4.2.1 est disponible sur le poste.

## Plan

- [x] Suite de tests + syntaxe sur PHP 7.4, 8.3 et 8.5 : 101/101 partout
- [x] Lecture des différences du cœur 7.1.4 → 7.2 bêta 5 (agent) : rien ne touche l'extension
- [x] Site WordPress 7.1.4 : scénario navigateur (26 étapes)
- [x] Corriger les défauts trouvés (ci-dessous), tests unitaires à jour (129)
- [x] Rejouer le scénario complet sur 7.1.4 et sur 7.2 bêta 5 (28/28 chacun)
- [x] Relecture indépendante du correctif (Codex, 2 passes) : constats 4 et 5 ci-dessous
- [x] Préparer la 1.2.3 (version, readme, CHANGELOG, .pot, zip, script SVN) et la
      commande unique de publication
- [x] Doc (STATUS, mémoire), commit local (pas de push avant le « oui »)

## Constats

1. **Champ Turnstile par formulaire cassé sur les pages en cache d'Elementor**
   (mesuré, Elementor 4.2.2 et 4.4.0) : 1re visite après vidage du cache = widget
   + scripts ; visites suivantes = case du widget vide, aucun script, envoi refusé.
   Cause : le cache d'Elementor réenfile les scripts mémorisés (`cwebts`,
   `cwebts-api`), mais l'extension ne les enregistre qu'en affichant le widget ;
   sur une page en cache, WordPress ignore des scripts qu'il ne connaît pas.
   Correctif : enregistrer (sans charger) les deux scripts sur `wp_enqueue_scripts`.
2. **Clés saisies ou changées après la mise en cache** (mesuré) : formulaire sans
   widget, envois refusés, jusqu'à 24 h. Correctif : la purge de la 1.2.2 se
   déclenche aussi quand change un réglage qui façonne le widget (clés, thème,
   taille, apparence, langue), plus seulement la case « tous les formulaires ».
3. **Plugin Check 2.1.0+ : 3 erreurs « OffloadedContent »** sur les chaînes qui
   contiennent `cloudflare.com` (règle élargie le 16 août à toutes les chaînes ;
   2.0.0 ne les signale pas sur le même code). Légitimes : lien vers le tableau de
   bord, adresse de vérification, script que Cloudflare interdit de relayer ou de
   mettre en cache. Correctif : `phpcs:ignore` justifié sur les 3 lignes.

4. **Formulaire protégé dans un modèle réutilisé** (relecture Codex, reproduit sur
   7.1.4) : page A = formulaire protégé puis modèle T via `[elementor-template]` ;
   page C = T seul. Après une visite de A, C affichait la case du widget sans
   aucun script. Le cache de T ne retient que les scripts que T ajoute à la file,
   et ils y étaient déjà. Correctif : les formulaires qui portent le champ (tous
   en mode « tous les formulaires ») sont exclus du cache d'éléments, via le filtre
   `elementor/element/is_dynamic_content`. Étape ajoutée au scénario ; sans le
   correctif, elle échoue seule (27/28).
5. **Pages déjà en cache au moment de la mise à jour** (2e relecture Codex,
   mesuré sur 7.1.4) : un modèle mis en cache par la 1.2.2 restait sans script
   avec le nouveau code, jusqu'à 24 h. Correctif : l'extension retient sa version
   (option `cwebts_version`) et vide une fois le cache d'éléments quand elle change.

À signaler sans y toucher (antérieur, hors sujet) : un commentaire publié par
XML-RPC (`wp.newComment`) passe par `preprocess_comment` et serait refusé quand la
protection des commentaires est active ; le commentaire de
`Widget_Renderer::filter_script_tag()` parle d'async alors que seul `defer` est posé.

Signalé par Codex, non traité : formulaire protégé inséré par AJAX sur une page
sans widget (mode par formulaire), caches de pages ou CDN qui n'écoutent pas la
purge d'Elementor, coût de la purge des CSS d'Elementor sur un gros site.

## Bilan

- Compatibilité : WordPress 7.1.4 et 7.2 bêta 5 sans changement de code requis
  par le cœur. « Tested up to » reste à 7.1 jusqu'à la RC de la 7.2.
- Quatre défauts corrigés, tous liés au cache d'éléments d'Elementor 4 (dont le
  mode par défaut de l'extension, cassé depuis au moins août), plus les
  annotations Plugin Check.
- Preuves : 129 tests sur PHP 7.4, 8.3 et 8.5 (14 défauts volontaires attrapés) ;
  scénario de 28 étapes sur 7.1.4 et 7.2 bêta 5, 0 erreur console, aucune ligne
  de l'extension dans `debug.log` ; Plugin Check 2.2.0 « No errors found ».
- Publication : sur le « oui » d'Alexandre, le 2026-11-11 à 13 h 42 (Toronto).
  GitHub (commit `a0541c6`, étiquette et release `v1.2.3`), SVN wp.org rév. 3796883.
  Vérifié : l'API WordPress.org annonce la 1.2.3, zip public identique au dépôt.

## Rendez-vous du 17 novembre : WordPress 7.2 RC1 (fait)

Quand : à la version candidate de WordPress 7.2 (RC1 prévue le 17 novembre, sortie le
8 décembre, d'après make.wordpress.org/core/7-2/), au plus tard au rendez-vous de fin novembre.

- [x] Recréer un site de test sur la 7.2 RC avec la recette de `tests/e2e/README.md`. Les
      sites du 11 novembre ont été fermés et supprimés. Elementor Pro : **demander à
      Alexandre l'archive de la version la plus récente** (ça ne le dérange pas, dit-il le
      11 novembre). Relevé ce jour-là : aucune copie plus récente que la 4.2.1 sur le poste
      (LC_academie dans `~/.wp-env` ; les sites de `~/Apps-coding` sont en 3.x).
- [x] Relever les versions du jour : WordPress, Elementor, WooCommerce, Plugin Check.
- [x] Rejouer le scénario de 28 étapes, Plugin Check dans sa dernière version,
      `php tests/run-tests.php` sous PHP 7.4, 8.3 et 8.5, et relire `debug.log`.
- [x] Si tout passe : « Tested up to: 7.2 » dans `readme.txt`, sans nouvelle version.
      Sur le SVN, changer le readme de `trunk/` **et** de `tags/1.2.3/` : quand l'étiquette
      stable existe, WordPress.org ne lit plus rien dans `trunk` (vérifié le 11 novembre
      dans le guide « How your readme.txt works »). Commit et push sans attendre. Alexandre
      a dit de faire cet envoi SVN du readme sans lui redemander (11 novembre).
- [ ] Revoir les points signalés non traités (`docs/STATUS.md`, « Limites connues ») :
      formulaire inséré par AJAX sur une page sans widget, caches de pages ou CDN.

Bilan du 17 novembre (heure de Toronto) :

- RC1 vérifiée : archive en ligne à 10 h 41 (fichier de version `7.2-RC1`), annonce publiée
  vers 11 h 20, API de mise à jour sur `7.2-RC1-65559`.
- Versions : Elementor 4.4.1 (nouvelle), Elementor Pro 4.4.1 (archive fournie par Alexandre),
  WooCommerce 11.3.0, Plugin Check 2.2.0. Site wp-env en PHP 8.5.
- Bêta 5 → RC1 : 273 fichiers diffèrent ; aucune ligne modifiée ne touche un crochet de
  l'extension (une seule ligne citant `wp_enqueue_script`, dans la page des connecteurs).
  Le module « secrets » de la bêta 5 est retiré de la RC1 ; l'extension ne s'en servait pas.
- Scénario 28/28, 0 erreur console ; Plugin Check « No errors found » ; 129 tests sur
  PHP 7.4, 8.3 et 8.5 ; `debug.log` : 1 avis d'Elementor Pro (PHP 8.5), rien de l'extension.
- « Tested up to: 7.2 » : commit Git, SVN rév. 3807781 (readme de `trunk/` et `tags/1.2.3/`,
  11 h 21), envoyé sans redemander, selon l'accord du 11 novembre.
- Points signalés non traités (formulaire inséré par AJAX, caches de pages ou CDN) : rien de
  nouveau, toujours ouverts.

Prochain rendez-vous : fin novembre (rendez-vous mensuel), puis la sortie de la 7.2 prévue
le 8 décembre. Rejouer le scénario sur la version finale ; aucun changement de readme prévu.

# Rendez-vous de fin de mois — 30 novembre 2026

Consigne du Chef : vérifier WordPress et Elementor du jour, la compatibilité, l'assurance qualité
en local, préparer une version seulement si elle est utile, supprimer les sites d'essai à la fin.

## Plan

- [x] Relever les versions du jour
- [x] Tests unitaires sous PHP 7.4, 8.3, 8.4 et 8.5
- [x] Lire les différences du cœur 7.1.4 → 7.1.5 et 7.2 RC1 → RC3
- [x] Scénario de 28 étapes sur 7.1.5 (PHP 8.3) et 7.2 RC3 (PHP 8.5), Plugin Check, `debug.log`
- [x] Forum d'aide WordPress.org
- [x] Décider s'il faut une version : non (ci-dessous)
- [x] Supprimer les sites d'essai

## Bilan (heure de Toronto)

- Versions relevées à 10 h 45 : WordPress stable 7.1.5 (annoncée le 18 novembre) ; 7.2 RC3
  (annoncée le 24 novembre, pas de RC4 en ligne, sortie prévue le 8 décembre) ; Elementor 4.4.2
  (24 novembre) ; WooCommerce 11.3.1 ; Plugin Check 2.2.0. Elementor Pro testé : 4.4.1, la plus
  récente sur le poste. La page du journal d'Elementor Pro charge sa liste par script : je n'ai
  pas pu savoir si une Pro plus récente existe.
- Tests unitaires : 129/129 sous PHP 7.4, 8.3, 8.4 et 8.5.
- Cœur : 7.1.4 → 7.1.5 = 28 fichiers (correctifs : droits sur les commentaires, codes courts, XML-RPC,
  requêtes) ; RC1 → RC3 = 88 fichiers. Aucun crochet utilisé par l'extension ne change. La RC3
  ajoute à la réponse rapide aux commentaires de l'administration (`replyto-comment`) un refus
  des types `note` et `reaction`, avant `wp_new_comment` : l'étape du scénario qui couvre cette
  réponse passe.
- Scénario 28/28 sur 7.1.5 (PHP 8.3) et sur 7.2 RC3 (PHP 8.5.13), avec Elementor 4.4.2,
  Elementor Pro 4.4.1 et WooCommerce 11.3.1. Erreurs de console : avertissements React de
  l'application d'Elementor et une coupure réseau passagère du navigateur, aucune de l'extension.
- Plugin Check 2.2.0 : « No errors found » sur les deux sites. `debug.log` : aucune ligne de
  l'extension (un avis de traduction de WooCommerce, une dépréciation PHP 8.5 d'Elementor Pro,
  des dépréciations de WP-CLI).
- Forum d'aide : aucun fil. L'API WordPress.org annonce 300 installations actives.
- **Pas de nouvelle version** : rien à corriger, « Tested up to: 7.2 » est en ligne depuis le
  17 novembre.
- Incident d'environnement : le nœud de sortie Mullvad de Tailscale coupait tout le trafic entre
  le poste et les conteneurs Docker (piège noté dans `lessons.md`). Alexandre a ajouté la règle
  de routage. Mon premier script de montage a copié `tests/e2e/setup.php` dans `/tmp` d'un
  conteneur arrêté d'un autre projet (`wp-env-siteweb-9d5bbd42-cli-1`) ; rien n'y a été exécuté. Retiré à 11 h 50 avec l'accord d'Alexandre (conteneur démarré, fichier supprimé, conteneur arrêté).
- Sites d'essai supprimés (`wp-env destroy`) : plus aucun conteneur, image, volume, réseau ni
  dossier `cwebts` dans Docker et `~/.wp-env`.

Prochain rendez-vous : la sortie de la 7.2 (prévue le 8 décembre) : rejouer le scénario sur la
version finale, sans changement de readme prévu. Alexandre fournira l'archive Elementor Pro à jour après la sortie de la 7.2 (dit le 30 novembre) : la lui demander ce jour-là s'il ne l'a pas déposée dans `~/Téléchargements/`. Puis la fin décembre. Toujours ouverts (voir
`docs/STATUS.md`, « Limites connues ») : formulaire inséré par AJAX sur une page sans widget,
caches de pages ou CDN.
