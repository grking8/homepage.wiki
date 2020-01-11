## Linux / macOS

- Install Docker and ensure the Docker daemon is running
- Clone the repository `git clone https://github.com/family-guy/homepage.git`
- From the project root, `docker build --tag homepage-dev . --file Dockerfile.dev`
- With the image built, start a container 

```docker
docker run --name homepage-dev --publish 4000:4000 --publish 35729:35729 \
--volume /path/to/homepage:/homepage --rm homepage-dev
```

- Navigate to `http://localhost:4000`, you should see the site running
- The site should update automatically after updates to source files (the first
  change might require a manual refresh in the browser)
- To remove all stopped containers, `docker container prune`

## Troubleshooting

If when running `jekyll serve` you get gem not found error, e.g.

```
Could not find <gem-name> in any of the sources (Bundler::GemNotFound)
```

Can check the gem is missing with `gem query --local`. If it is missing,

- `sudo gem install <gem-name>` (without version number)
- Add `<gem-name>` to `Gemfile`
- `bundle install`
- `jekyll serve`
- If above does not work, try `bundle exec jekyll serve`

