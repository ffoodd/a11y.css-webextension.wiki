En phase de développement, vous aurez besoin de tester une version non _packagée_ de l’extension. Avant de la charger dans votre navigateur, lancez la commande `npm run webext` pour _packager_ votre travail.

## Firefox

1. Ouvrez `about:debugging` dans un nouvel onglet ;
2. Cliquez sur « Charger un module temporaire » ;
3. Sélectionnez l’archive `a11ycss-webextension-firefox.zip` dans le répertoire où vous avez cloné le dépôt du projet **a11y.css** ;
4. Et voilà, l’extension fonctionne.

Vous pouvez désormais utiliser la console du navigateur à l’aide de `Ctrl+Shift+J`, pour voir ce qu’il se passe. 

## Chrome

1. Ouvrez `chrome://extensions/` dans un nouvel onglet ;
2. Cliquez sur « Mode développeur » en haut à droite ;
3. Cliquez sur « Charger l’extension non empaquetée » ;
4. Sélectionnez l’archive `a11ycss-webextension-chrome.zip` dans le répertoire où vous avez cloné le dépôt du projet **a11y.css** ;
5. Et voilà, l’extension fonctionne.