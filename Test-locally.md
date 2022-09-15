When developping, you'll need to test an unpackaged version. Before loading it to your browser, first run 
`npm run webext` to package your work.

## Firefox

1. Open `about:debugging` in a new tab
2. Click on "Load a temporary module"
3. Fetch the `a11ycss-webextension-firefox.zip` file from the folder where you have copied the **a11y.css** project.
   ![The “About: debugging panel”](readme_images/about_debugging.png)
4. And *voilà*, the extension is running.
   ![The icon in Firefox's toolbar, among other friends](readme_images/webext_icon_running.png)

Then you can run the Browser console `Ctrl+Shift+J` to see what's happening. You may see some errors that won't happen once the application will be properly packaged and distributed. Bear with us.

## Chrome

1. Open `chrome://extensions/` in a new tab
2. Click "Developer mode" in the top right
3. CLick on "Load Unpacked"
5. Fetch the `a11ycss-webextension-chrome.zip` file.
   ![The “Loading Chrome extension”](readme_images/chrome_extension_load.png)
6. And *voilà*, the extension is running.
   ![The “Chrome extension”](readme_images/chrome_extension.PNG)