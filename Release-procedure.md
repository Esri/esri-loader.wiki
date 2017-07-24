After all commits to be released have been merged into master, on master, run:

```
npm version minor
git push origin --tags
npm publish
```

Then go to [Releases](https://github.com/Esri/esri-loader/releases/), click the link for the tag you just pushed, then click on the "Edit Tag" button to add a title and description of what was included in the release.

