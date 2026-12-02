## Overview

This is the github repo for the griffith lab [website](http://griffithlab.org). The website uses the static site generator [jekyll](https://jekyllrb.com/) and is based on the [Feeling Responsive jekyll theme](https://github.com/Phlow/feeling-responsive). Development occurs on the dev branch, the live site is located on the master branch.

## Running the Site Locally with Docker (Recommended)

Docker provides a ready-made Ruby/Jekyll environment, so nothing else needs to be installed. To serve the site locally with docker run the following commands:

1. Clone the repo `$ git clone git@github.com:griffithlab/griffithlab.org.git`
2. Pull the docker image `$ docker pull griffithlab/griffithlabdev:0.0.1`
3. Run the docker `$ docker run -p 4000:4000 -v ~/git/griffithlab.org/:/opt/git/griffithlab.org -it griffithlab/griffithlabdev:0.0.1`

Make sure that the above command has correct path to cloned git repo (The first part specified with -v option). The site should now be running on localhost port 4000. Changes to files will show up interactively on localhost:4000. Press Ctrl-C to stop the server.

**Note:** The Dockerfile for this image is maintained in [this repo](https://github.com/griffithlab/griffithlab.org/blob/master/docker/) and the image itself is hosted on [dockerhub](https://hub.docker.com/r/griffithlab/griffithlabdev).

**Note:** The _config.yml and _config_dev.yml files are only read during the initial serve, changing these files will require re-running step 3 for changes to appear.

## Running the Site Locally without Docker (Ruby/Bundler)

If you prefer not to use docker, you can serve the site with a local Ruby installation (Ruby 3.x is known to work). Run the following commands:

1. Clone the repo and cd into it `$ git clone git@github.com:griffithlab/griffithlab.org.git`
2. Install the bundler `$ gem install bundler`
3. Install gems `$ bundle install`
4. Run jekyll and watch for changes `$ bundle exec jekyll serve --config _config.yml,_config_dev.yml --watch`

The site should now be running on localhost port 4000. Changes to files will show up interactively on localhost:4000

**Note:** The _config.yml and _config_dev.yml files are only read during the initial serve, changing these files will require re-running step 4 for changes to appear.

**Note:** Docker and local Ruby share the same (untracked) `Gemfile.lock`, and a lockfile written by one may not work with the other. If you switch between the two methods and get a `Bundler::GemNotFound` error, delete `Gemfile.lock` and start the server again; it will be regenerated.

## License

The code for this site is licensed under an MIT license, images may have specific attribution requirements and are licensed individually under assets/img/image_attribution
