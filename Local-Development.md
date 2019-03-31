## Setup

### Linux

- Clone the repository `git clone https://github.com/family-guy/homepage.git`
- Install Jekyll, e.g. on Ubuntu (as superuser)
    * `apt-get update`
    * `apt-get upgrade`
    * `apt-get install ruby-full`
    * `gem install jekyll`. Check `jekyll --version`. If error:
    * `gem install bundler`
    * `apt-get install zlib1g-dev`
    * `gem install nokogiri -v '1.8.1'`
    * `bundle install`
    * `jekyll --version`
- `cd /path/to/homepage`
- `jekyll serve`
- Navigate to `http://localhost:4000` in the browser, you should see the landing page

### macOS

- Clone the repository `git clone https://github.com/family-guy/homepage.git`
- Install system command line tools `xcode-select --install`
- Check `ruby --version` is at least `2.2.5`
- `gem install bundler jekyll`
- `bundle install`
- Check `jekyll version` works
- `cd /path/to/homepage`
- `jekyll serve`
- Navigate to `http://localhost:4000` in a browser, you should see the landing page

## Installing gem packages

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

