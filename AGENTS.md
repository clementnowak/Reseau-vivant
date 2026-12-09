<!-- bmad:context -->
<!-- Verified 2026-12-09 against 4f2f3aa. Managed by bmad-project-context; edits inside this block are replaced on refresh. Keep anything you want preserved outside the markers. -->

## reseau-vivant

Site éducatif gratuit sur les réseaux alimentaires (« qui mange qui »), pour les 8 à 16 ans. HTML, CSS et JavaScript sans framework ni build, hébergé sur Netlify. Un univers par dossier dans `univers/` (savane, récif, airs). Audits et décisions dans `docs/`, évolutions dans `CHANGELOG.md`.

## Policy

- Jamais de push direct sur `main` : une branche, puis une pull request avec la CI verte.
- Coût de fonctionnement 0 €. Ajouter ni dépendance d'exécution (Playwright reste réservé aux tests), ni traceur, ni cookie, ni compte, ni service payant ou externe.
- Pas de script ni de style inline : la CSP de `netlify.toml` (`script-src 'self'; style-src 'self'`) les bloque. Mettre le code dans un fichier `.js` ou `.css` du site.
- Une relation alimentaire sans source vérifiée n'apparaît pas : la retirer plutôt que la garder. Une URL de source se vérifie, elle ne s'écrit jamais de mémoire.
- Silhouettes : licences CC0 ou domaine public uniquement, crédits dans `docs/credits-silhouettes.md`.
- Ne jamais éditer à la main les fichiers générés : modifier le script, puis régénérer.
  - `univers/<id>/cartes.html` ← `python3 tools/generer-cartes.py <geojson Natural Earth> <racine du site>` (écrit les trois univers d'un coup).
  - `univers/<id>/silhouettes.js` ← `tools/silhouettes/3-construire.py` ; ses chemins sont codés en dur sur une autre machine, les adapter d'abord (voir `tools/silhouettes/README.md`).

## Where things are

- Données d'un univers : `univers/<id>/donnees.js`, déclarées dans `univers/registre.js`.
- Ajouter un univers : suivre `docs/ajouter-un-univers.md` en entier avant de fusionner.
- `coulisses.html` affiche des chiffres (relations, êtres vivants, univers) que `npm run verifier` compare aux données.

## Running and verifying

- `npm test` lance `verifier` puis `test:parcours`. Le parcours exige Chromium : `npx playwright install chromium` d'abord, ou `CHROME_PATH`.
- La CI utilise Node 22 et Playwright 1.49.1 (épinglé).
- Après tout ajout ou retrait d'espèce ou de lien, mettre à jour les chiffres de `coulisses.html`, le README et `CHANGELOG.md`, sinon `npm run verifier` échoue.

## Conventions that differ from defaults

- Le texte du site, les commits et ce fichier sont en français. Code, identifiants et noms de fichiers gardent leur forme d'origine : `id` en minuscules sans accent.
- Public de 8 à 16 ans : ton de curiosité et d'émerveillement, jamais moralisateur ; vocabulaire expliqué.

## Known pitfalls

- Signaler toute incohérence trouvée, sans la corriger sans accord.

<!-- /bmad:context -->
