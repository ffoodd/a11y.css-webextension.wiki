## File organisation

The scripts are in `webextension/scripts/` and organised as follow:

```
popup/
├── popup.js
├── index.html
├── popup.css
|
scripts/
├── init.js
├── option.js
├── reporter.js
├── setting.js
├── switch.js
|
├── injected/
│   ├── alt.js
│   ├── alt.css
|
├── background/
│   ├── main.js
|
├── _locales/
│   ├── en/messages.json
│   ├── es/messages.json
│   ├── fr/messages.json
│   ├── gr/messages.json
│   ├── pl/messages.json
│   ├── ru/messages.json
```

## Debugging storage

```javascript
// @note Debugging storage
// @see https://developer.chrome.com/docs/extensions/reference/storage/#synchronous-response-to-storage-updates
chrome.storage.onChanged.addListener((changes, namespace) => {
	for (let [key, { oldValue, newValue }] of Object.entries(changes)) {
		console.log(
			`Storage key "${key}" in namespace "${namespace}" changed.`,
			`Old value was "${oldValue}", new value is "${newValue}".`
		);
	}
});
```