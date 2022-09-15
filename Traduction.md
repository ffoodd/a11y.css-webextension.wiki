Si vous voulez ajouter un nouveau contenu, avoir besoin de textes, ou ajouter une nouvelle traduction complète.
Voici les deux étapes à suivre.

### Localiser le texte

En ajoutant un élément d’interface à la fenêtre de l’extension, vous devez la localiser. C’est très, très simple : ajoutez simplement la classe `localizeMe` sur votre élément HTML et assurez-vous qu’il dispose d’un `id`, et c’est fait !

### Tranduire le texte

Il y a un fichier `locales.js` dans le répertoire `scripts` qui gère toutes les chaînes. Pour chaque chaîne, vous devez fournir l’`id` de l’élément HTML ciblé en guise de clé, et la fenêtre de l’extension chargera votre traduction quand nécessaire.