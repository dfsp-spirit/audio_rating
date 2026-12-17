audio_rating Developer Information
-----------------------------------


## Making a Release

* Bump version and ensure it is identical in these files (e.g., `0.8.1`):
      - `frontend/src/constants.js`
      - `backend/src/audiorating_backend/__init__.py`
* Make sure all changes are logged in `CHANGES`, and that they are in a section labeled with the correct version, add a new `Current WIP` section above it
* Push to github and ensure all tests are green on CI
* If all tests are green, tag the commit with the new version with a `v` as prefix, e.g., `v0.8.1`: ```git tag v0.8.1 <commit_hash>```
* Build backend: ```cd backend && uv build```. This will place the wheel file in `backend/dist/`.
* Create a release on GitHub, copy the CHANGES section of the correct version into the description field, and attach the wheel file you build earlier


