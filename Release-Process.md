The instructions below assume that you have commit rights on the project and have agreed with the community that a release is due.

* Make sure your local copy of the code is up to date and run BoaviztAPI locally
* Check the version number in the file `pyproject.toml` matches your release
  * If not, use [`poetry version`](https://python-poetry.org/docs/cli/#version) to update it, e.g. `poetry version patch`
  * Create and merge a PR with the change
* Pull the branch `dev-clever`, merge the changes from `main` and push
* Test the API on (https://dev.api.boavizta.org/)
* Check that the [dev version of DataVizta](https://boavizta-dataviz.cmakers.io/cloudimpact) works fine and reflects the latest changes
* If everything is OK, generate a new release from https://github.com/Boavizta/boaviztapi/releases
  * Create a new tag 'vx.x.x' as part of it
  * Automatically generate the release notes
  * Check the Github Actions triggered by the release, and that the image is available in the [container registry](https://github.com/Boavizta/boaviztapi/pkgs/container/boaviztapi)
* Pull the branch `run-clever`, merge the changes from `main` and push. This will update the demo of the API.
* Change the version number in the file `pyproject.toml` to the next version number, commit and push to main
* Create a new [milestone](https://github.com/Boavizta/boaviztapi/milestones) for the next release and close the one for the release you just made

Finally tell the community that the new release is available.