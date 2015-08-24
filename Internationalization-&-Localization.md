### ControverSciences uses i18n (https://github.com/svenfuchs/rails-i18n)

All the translations for models, views, helpers and controllers are in the config/locales/ folder.

The only views that aren't i18n compatible are the following:

- /static_pages/_home.html.erb
- /static_pages/_chart.html.erb
- /static_pages/terms.html.erb
- /static_pages/about.html.erb
- /static_pages/newsletter.html.erb

As such they would need a localized counterpart, for example /static_pages/terms.en.html.erb
