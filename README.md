# Sillage — site vitrine de parfum

Site statique d'une seule page (HTML, CSS et JavaScript réunis dans `index.html`). Aucune installation, aucune dépendance à installer.

## Contenu

- `index.html` — tout le site : héros animé, trois parfums avec pyramide olfactive dépliable, section atelier, test « Quel sillage est le vôtre ? », contact et lettre d'inscription.
- `.nojekyll` — dit à GitHub Pages de publier les fichiers tels quels.

## Mettre en ligne sur GitHub Pages

1. Sur github.com, créez un dépôt **public** nommé `mon-site-parfum` (ou `<votre-pseudo>.github.io` pour être à la racine de l'adresse).
2. « Add file » → « Upload files » : déposez `index.html`, `README.md` et `.nojekyll`, puis « Commit changes ».
3. Dans le dépôt : **Settings → Pages → Build and deployment → Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
4. Une minute plus tard, le site est en ligne à l'adresse `https://<votre-pseudo>.github.io/mon-site-parfum/`.

Chaque modification de `index.html` sur GitHub met le site à jour automatiquement.

## Modifier le site

- **Couleurs** : en haut du `<style>`, les variables `--encre`, `--craie`, `--iris`, `--absinthe`, `--ambre`. Chaque parfum a sa couleur d'accent (`.parfum--iris`, `.parfum--verveine`, `.parfum--cedre`).
- **Textes des parfums** : dans `<section id="parfums">`, chaque `<article class="parfum">` contient le nom, l'accroche, les notes, le prix et la pyramide (Tête / Cœur / Fond).
- **Adresse de contact** : remplacez `bonjour@sillage-parfums.fr` (elle apparaît dans la section contact et dans les liens « Demander un échantillon »).
- **Test** : les questions et les résultats sont dans le `<script>`, dans les objets `QUESTIONS` et `RESULTATS`.

## À savoir

- Les polices (Bodoni Moda et Instrument Sans) viennent de Google Fonts ; sans connexion, le site retombe sur des polices système.
- Le formulaire de lettre est une démonstration : il valide l'adresse et affiche un message, mais n'envoie rien. Pour recevoir vraiment les inscriptions, il faudra un service comme Formspree ou Buttondown.
- Le site est une démonstration : marque, adresse et prix sont fictifs.
