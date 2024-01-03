1.  See [here](https://github.com/OpenLiberty/liberty-tools-vscode/blob/main/DEVELOPING.md#building-liberty-tools-for-visual-studio-code). This all worked fine on Windows w/ npm
* This step `npm run buildLcls` is something to do in this vscode repo, not the LCLS repo.  It will build the commonly-checked out LCLS though. 
2. Had a bit of a hard time debugging a released version... (LCLS is separately tagging XML, LS so can't build against a local version of a true release).   
* It was easier to do an LCLS SNAPSHOT
  * From LTV, also need to update gulpfile.js to snapshot, also update  package.json, src/extension.ts

