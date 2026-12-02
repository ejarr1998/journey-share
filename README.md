# Journey share

The page family members see when a parent shares photos from Journey.

- Live at `https://journey-share-a35f9.web.app/s/<link>`.
- Every push to `main` deploys: security rules first, then the site. `/deploy.json` on the live site
  says which commit is live and whether the rules deployed.
- Journey (the home server) creates links with the project's private key, stamps every file with
  the link's end date, and deletes everything when a link ends (2 weeks) or is turned off.
- Visitors read with plain HTTPS calls; there is no Firebase SDK and no API key on the page.

Deploy needs these roles on the github-action account: Firebase Hosting Admin, Firebase Rules Admin, Cloud Datastore Index Admin, Service Usage Consumer, Cloud Storage for Firebase Viewer.
