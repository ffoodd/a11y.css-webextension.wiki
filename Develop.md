## Working locally

NPM scripts are really rough as of now, and only working on Unix OSes. Some of them rely on `mkdir`, `rename`, `rm -rf` and `cp -r`. 
They could be improved with `shx` or something, but `rename` is harder and would probably require a Node script as a replacement.

## Debugging storage

If you find yourself struggling with storage, here's a little trick to log storage changes.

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