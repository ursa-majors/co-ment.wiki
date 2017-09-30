Sage missive from Dave, circa Sept 6 2017

rebuilding glitch client:
1. build `index.js` on local files system
2. Load in to the `assets` folder on glitch
3. Click on the new asset and 'copy url'
4. Open the console, `wget <copied url>`
5. The output from that command will show you where the file was copied.  Copy THAT file name and
6 `mv <copied filename> /app/client/build/index.js`