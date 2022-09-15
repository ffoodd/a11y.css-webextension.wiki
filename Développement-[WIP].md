## FOrganisation des fichiers

Les scripts sont placés dans `webextension/scripts/` et organisés comme suit :

```
scripts                   Main folder for scripts
|
|-* constants.js          Constants for browsers
|-* locales.js            All strings
|-* utils.js              What it says on the cover: utilities
|-* [all other JS]        One script per functionality
|
|-- injected              Content scripts
|-- background            Background scripts
```


## API entre l’extension et les pages

Chaque script qui a besoin d’éxecuter un script de contenu doit l’appeller de cette façon :


```javascript
browser.tabs.query({ active: true, currentWindow: true }).then((tabs) => {
	browser.tabs.sendMessage(tabs[0].id, {
		a11ycss_action: "checkalts",
		// [… other parameters …]
	});
});
```

Par exemple, ceci va être écouté par le script de contenu injecté `checkalt.js`, qui réagira en conséquence :

```javascript
browser.runtime.onMessage.addListener((message) => {
	if (message.a11ycss_action && message.a11ycss_action === "checkalts") {
		// c’est ici que les actions seront appelées
	}
});
```


## Stockage des statuts par onglet

En utilisant l’extension navigateur, vous pouvez avoir besoin d’appliquer différents réglages à plusieurs onglets en même temps. Ainsi vous aurez besoin que chaque onglet retienne le status des outils d’a11y.css, vous permettant de passer d’un onglet à l’autre sans avoir besoin de rehcarger la page.

Ceci est rendu possible grâce à [l’API _Browser Storage_](https://developer.mozilla.org/fr/docs/Mozilla/Add-ons/WebExtensions/API/storage).

### Stocker les statuts

Cette méthode est appelée au clic sur un bouton de réglage qui déclenche une activation.


```javascript
function storeTextSpacingStatus(strStatus) {
	// Get current tab ID
	browser.tabs.query({ active: true, currentWindow: true }).then((tabs) => {
		// Get a11y.css stored status
		browser.storage.local.get("textSpacingStatus").then(
			// when we got something
			(item) => {
				let textSpacingStatus = [];
				if (item && item.textSpacingStatus) {
					textSpacingStatus = item.textSpacingStatus;
				}
				// Add or replace current tab's value
				textSpacingStatus[tabs[0].id] = {"status": strStatus};
				// And set it back to the storage
				let setting = browser.storage.local.set({ textSpacingStatus });
				setting.then(null, onError); // just in case
			}
		);
	});
}
```

### Get status

```javascript
function textSpacingOnload() {
	let getStatus = browser.storage.local.get("textSpacingStatus");
	getStatus.then(
		// when we got something
		(item) => {
			if (item && item.textSpacingStatus) {
				browser.tabs.query({ active: true, currentWindow: true }).then((tabs) => {
					// If a setting is found for this tab
					if (item.textSpacingStatus[tabs[0].id]) {
                                          // Set switch button state to current setting's status
						btnTextspacing.setAttribute('aria-checked', item.textSpacingStatus[tabs[0].id].status);
					}
				});
			}
		},
		// we got nothing
		onError
	);
}
textSpacingOnload();
```

### Nettoyer les status

Dès que vous redémarrez votre navigateur ou changez la localisation d’un onglet (vers une nouvelle URL), le statut des réglages doit être nettoyé.

C’est ce à quoi sert le fichier `main.js` dans le répertoire `background` :

```javascript
function unsetStatuses(tabId, changeInfo, tabInfo) {
    if (changeInfo.url) {
        let getTextSpacingStatus = browser.storage.local.get("textSpacingStatus");
        getTextSpacingStatus.then(
            (item) => {
                if (item && item.textSpacingStatus && item.textSpacingStatus[tabId]) {
					let textSpacingStatus = item.textSpacingStatus;
					textSpacingStatus[tabId] = {"status": false};
					let setting = browser.storage.local.set({ textSpacingStatus });
					setting.then(null, onError);
                }
            }
        );

        // Repeat this for each setting!
    }
}

browser.tabs.onUpdated.addListener(unsetStatuses);

function unsetStorages() {
	let clearStorage = browser.storage.local.clear();
	clearStorage.then(onCleared, onError);
}

browser.runtime.onStartup.addListener(unsetStorages);
```