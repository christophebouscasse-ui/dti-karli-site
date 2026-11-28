# Site web — DTI EURL Emmanuel KARLI

Site vitrine statique (HTML/CSS/JS, aucune dépendance externe, aucun cookie, aucun traceur),
construit à partir des documents du dossier Google Drive « site dtg47 » :
- identité, adresse, téléphones, e-mail, SIRET (en-tête du rapport termites KARLI 2611001) ;
- services (plaquette « manu karly.docx ») : DDT/DTG, amiante, plomb (CREP), termites, DPE,
  audits énergétiques, électricité, mesurages, états parasitaires, DTG copropriété, ERNMT ;
- certifications Bureau Veritas n° 14485126 et validités (PDF « CERTIFICATION VERITAS 2031.pdf ») ;
- statut d'expert de justice près la CA d'Agen, spécialité C-11 « Polluants du bâtiment » (amiante, plomb) :
  liste officielle des experts 2026 de la Cour d'Appel d'Agen (cours-appel.justice.fr) et annuaire de la
  Compagnie des Experts de Justice près la CA d'Agen (cej-agen.fr/trouvez-un-expert/) ;
- formulaire de contact = le Google Form « Formulaire de contact - DTI Emmanuel Karli » (iframe intégré) ;
- section « contrôle visuel des structures et toitures » : le texte « drone » du dossier appartenait
  au site d'une autre société (Drones Solutions, Mérignac) et n'a volontairement PAS été repris
  (aucune mention drone/DGAC, aucune coordonnée de ce tiers sur le site).

## Contenu des fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Page d'accueil (toutes les sections + contact) |
| `mentions-legales.html` | Mentions légales, RGPD, hébergement |
| `assets/styles.css` | Feuille de style responsive |
| `assets/script.js` | Menu mobile, scrollspy, retour en haut |
| `assets/favicon.svg` | Logo monogramme « DTI » (à remplacer par le vrai logo si disponible) |

## Publier gratuitement avec GitHub Pages

1. Créer un **nouveau dépôt public** sur GitHub, par ex. `christophebouscasse-ui/dti-karli-site`
   (ne pas réutiliser le dépôt privé CHRISTOPHE1 : GitHub Pages exige un dépôt public sur le plan gratuit).
2. Y créer les 5 fichiers à la **racine** (conserver le dossier `assets/`) :
   `index.html`, `mentions-legales.html`, `assets/styles.css`, `assets/script.js`, `assets/favicon.svg`.
3. Activer Pages : **Settings → Pages → Source : Deploy from a branch → branche `main`, dossier `/ (root)` → Save**.
4. Le site est en ligne sous ~1 minute à l'adresse :
   `https://christophebouscasse-ui.github.io/dti-karli-site/`

## Utiliser un nom de domaine perso (ex. dti-karli.fr)

1. Acheter le domaine chez un registrar (OVH, Gandi, Namecheap…).
2. Dans le dépôt, ajouter un fichier `CNAME` à la racine contenant une seule ligne : `www.dti-karli.fr`
   (ou `dti-karli.fr`).
3. Chez le registrar, créer les enregistrements DNS :
   - `A` sur `dti-karli.fr` → 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - `CNAME` sur `www` → `christophebouscasse-ui.github.io`
4. Dans GitHub : **Settings → Pages → Custom domain** → saisir le domaine → cocher « Enforce HTTPS ».
5. Dans `index.html`, remplacer le commentaire `canonical` par la vraie URL du site.

## Personnaliser

- **Logo** : remplacer `assets/favicon.svg` par le vrai logo (et éventuellement ajouter
  `<img src="assets/logo.png">` dans le header à la place du monogramme).
- **Couleurs** : variables CSS en haut de `assets/styles.css` (`--navy`, `--gold`…).
- **Formulaire** : l'iframe pointe vers le Google Form existant ; pour changer de formulaire,
  modifier l'URL dans la section `#contact` de `index.html`.
- **Hébergement** : si le site n'est plus sur GitHub Pages, mettre à jour la section « 2. Hébergement »
  de `mentions-legales.html`.

## Tester en local

```bash
cd site-dti
python3 -m http.server 8000
# ouvrir http://localhost:8000
```
