The instructions below assume that you have commit rights on the project and have agreed with the community that a release is due.

* Make sure your local copy of the code is up to date and run BoaviztAPI locally
* Check the version number in the file `pyproject.toml` matches your release
  * If not, use [`poetry version`](https://python-poetry.org/docs/cli/#version) to update it, e.g. `poetry version patch`
  * Create and merge a PR with the change
* Check the dev Clever Cloud deployment 
  * Synchronize the branch `dev-clever` with your tag (e.g. `git reset --hard v1.3.13`)
  * Wait for the Github Action to generate the `requirements.txt` file on that branch
  * Wait 5/10 minutes for it to be deployed
  * Test the API on (https://dev.api.boavizta.org/)
  * Check that the [dev version of DataVizta](https://boavizta-dataviz.cmakers.io/cloudimpact) works fine and reflects the latest changes
* If everything is OK, generate a new release from https://github.com/Boavizta/boaviztapi/releases
  * Create a new tag 'vx.x.x' as part of it
  * Automatically generate the release notes
  * Check the Github Actions triggered by the release, and that the image is available in the [container registry](https://github.com/Boavizta/boaviztapi/pkgs/container/boaviztapi)
* Update the main Clever Cloud deployment
  * Synchronize the branch `run-clever` with your tag
* Move to next version
  * Change the version number in the file `pyproject.toml` to the next version number, create and merge a PR
  * Create a new [milestone](https://github.com/Boavizta/boaviztapi/milestones) for the next release and close the one for the release you just made

Finally tell the community that the new release is available.