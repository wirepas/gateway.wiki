```title:Making a release```

Candidate, post and releases are done via Travis on a master branch tag. 

Travis will update PyPi, Docker Hub and (this repository's) GitHub releases.

Here are the steps to make a gateway release:

1. Update the manifest in manifest/gateway/stable.xml to point to the correct tags 
2. Submit the change to the manifest repo under the branch gateway/vX.Y.Z 
3. Tag the commit with gateway/vX.Y.Z  (use git push --tags)
3. Update the python transport service version under wirepas_gatewa/__about__.py to match the version set in (2.)
4. Submit the change
5. Once merge on master, tag the commit with vX.Y.Z and submit the tag
6: :sparkle: Wait for Travis to complete :sparkle: 
7: If this is a stable release, please merge the manifest branch into master
