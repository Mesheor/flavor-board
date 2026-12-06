# Flavor Board

A web page that shows the flavor board on a TV. You change the flavors by editing one text file. The board sorts them A to Z and keeps the same layout every time.

## What is in this folder

| File | What it does |
| --- | --- |
| `index.html` | The board itself. You never need to edit this. |
| `flavors.txt` | The list of flavors. This is the file you edit. |
| `photos/` | One photo per flavor. |

## Show it on a TV

Open the web address on the TV's browser.

- First screen: `https://mesheor.github.io/flavor-board/`
- To show the other flavors to the other tvs, add `?tv=2`, `?tv=3` and `?tv=4` to the address. Each TV shows its own 12 in A to Z order. (mostly) `?tv=1` is the first.

## Change the flavors

1. On GitHub project site, open `flavors.txt`.
2. Click the pencil icon (Edit).
3. Add a flavor to its according place (more details on flavors.txt), written as `Name | Description`. 
4. Click **Commit changes**. Refreshing the page should update the TV. 

To remove a flavor, simply add a '#' at the beginning. Flavor can be saved to be used at a different time if its added back.

## Add or change a photo

1. Save the photo as a `.jpg`, about 500 pixels wide.
2. Name it after the flavor in lowercase with dashes: `Mint Chip` becomes `mint-chip.jpg`. Take out any symbols: `Cheesecake Made with OREO®` becomes `cheesecake-made-with-oreo.jpg`.
3. On GitHub, open the `photos` folder, click **Add file**, then **Upload files**, and commit.

