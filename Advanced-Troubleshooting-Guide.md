# This is the Advanced Troubleshooting Guide for advanced users.

## The custom hackscript does not load!

### Here are the steps to get it working:

- First, open `background.js` in a text editor.
- Then, ctrl+f (or use ur eyes) and search for `const DEFAULT_SCRIPT_URL =`.
- Then set the existing default script url to whatever your custom script url is.
- Then check for any formatting errors because JavaScript is very cranky when it comes to errors.
- Then save your new `background.js` to the extension's folder
- Reload the unpacked extension in `chrome://extensions`, done.

***
## The CSP Headers don't get disabled!

### Here are the steps to get it working:

- First, open `rules.json` in a text editor
- Second, check the Inspect Element during the loading of `math.prodigygame.com`.
- Third, look for any x-frames or other types of CSP headers that are blocking Remote Code Execution along with it's id (it should most likely be 1).
- Fourth, if you find any, add them underneath `"action": {`, formatted like this: `{ "header": "x-content-security-policy", "operation": "remove" }`, make sure to have the `"operation": "remove"` tag.
- Fifth, check for any formatting errors because JSON is a little hard to check for formatting errors.
- Sixth, then save your new `rules.json` and add it to the extension's folder
- Seventh and finally, Reload the unpacked extension in `chrome://extensions`, done.