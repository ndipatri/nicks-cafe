# Nick's Cafe

The "Now Serving" sign for the TV next to the espresso machine: a vintage racing poster with the two beans in the grinders, one regular and one decaf.

It's a plain web page, served by GitHub Pages at **https://ndipatri.github.io/nicks-cafe/**. The tvBox next to the machine shows it through an ordinary website filter, like any other website.

## Changing the beans (from your phone)

1. **Add the bag photo.** On github.com (or the GitHub app), open this repo, go into the `photos` folder, tap **Add file → Upload files**, pick the photo, and tap **Commit changes**. Note its file name (for example `IMG_4821.jpg`).
2. **Say what it is.** Open `beans.json`, tap the pencil to edit, and change the bean's lines:

   ```json
   "regular": {
     "name": "Ethiopia Yirgacheffe",
     "roaster": "Counter Culture",
     "notes": "blueberry · jasmine · honey",
     "photo": "IMG_4821.jpg"
   },
   ```

   Keep the quotes and commas as they are. Anything left `""` is just left off the sign; a bean with no name reads "Coming soon". Then tap **Commit changes**.
3. The page updates a minute or two later. The TV shows it the next time it refreshes the picture (every 30 minutes).

You can delete an old photo from `photos` once it isn't in `beans.json`.

## If something's wrong

- **The sign says "Couldn't read beans.json"**: a quote or comma went missing in the last edit. Open `beans.json` and compare it with the example above.
- **A bean shows the plain paper bag**: its `photo` name doesn't match a file in `photos` exactly (capitals count), or it isn't a JPEG, PNG or WebP.
- **The TV still shows the old beans**: wait for its next refresh, or play Nick's Cafe again from the tvBox website.
