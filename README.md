# dadamachines website
https://dadamachines.com

contributions welcome.

## Local development

Use the Ruby version in `.ruby-version` (Ruby 3.3, matching CI). With chruby,
run `chruby ruby-$(cat .ruby-version)` in your terminal, or let chruby's
auto-switcher select it when you enter the project directory.

```sh
bundle install
bundle exec jekyll serve
```

To check a production build:

```sh
JEKYLL_ENV=production bundle exec jekyll build
node scripts/audit-built-site.mjs _site --all
```


## This site uses the bulma-clean-theme

[![Gem Version](https://badge.fury.io/rb/bulma-clean-theme.svg)](https://badge.fury.io/rb/bulma-clean-theme)
![Gem](https://img.shields.io/gem/dt/bulma-clean-theme.svg)

This is a clean and simple Jekyll Theme built with the [Bulma](https://bulma.io/) framework, providing a modern-looking site to start with. 

The theme uses [Alpine.js](https://github.com/alpinejs/alpine) for its interactive components, such as mobile navbar and notifications.


## License

The theme is available as open source under the terms of the [MIT License](https://opensource.org/licenses/MIT).

