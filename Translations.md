## Basic rules

1. Translations are managed/edited on [using POEditor](https://poeditor.com/projects/view?id=81417) to edit `*.strings` files.
1. All the translations are updated in a separated branch [`translations`](https://github.com/zalando-incubator/zalando-commerce-ios/tree/translations), which should be manually updated from `master` and after changes, merged with PR to `master` back.
1. Pull and push translations from GitHub to POEditor through [integrations](https://poeditor.com/github/projects)
1. Add new English translations only, all other languages are managed in POEditor, including updates to English.

[[https://github.com/zalando-incubator/zalando-commerce-ios/blob/master/wiki/contribution/translations-flow.png]]

## Update translation

**NOTE**: All integrations are tied to a single GitHub account:

> For privacy reasons, only the person owning the GitHub account can manage language files in GitHub repos. Administrators can't do this in the name of the owner who set the credentials.

(source: _[How to translate a language file from a GitHub project](https://poeditor.com/help/how_to_translate_a_language_file_from_a_github_project)_)

1. Import terms from GitHub [[https://github.com/zalando-incubator/zalando-commerce-ios/blob/master/wiki/contribution/translations-get-terms.png]]
1. **Only for English**: import translations from GitHub [[https://github.com/zalando-incubator/zalando-commerce-ios/blob/master/wiki/contribution/translations-import-translations.png]]
1. Update missing translations
1. Export translations to GitHub [[https://github.com/zalando-incubator/zalando-commerce-ios/blob/master/wiki/contribution/translations-export-to-github.png]]

## Adding new language

1. Add empty language file in the project, within `translations` branch
1. Add [GitHub integration](https://poeditor.com/github/projects) in the in POEditor to it
  * Step 1: [[https://github.com/zalando-incubator/zalando-commerce-ios/blob/master/wiki/contribution/translations-link-to-github-step1.png]]
  * Step 2: [[https://github.com/zalando-incubator/zalando-commerce-ios/blob/master/wiki/contribution/translations-link-to-github-step2.png]]
1. Translate needed keys through POEditor UI
1. Export translations to GitHub [[https://github.com/zalando-incubator/zalando-commerce-ios/blob/master/wiki/contribution/translations-export-to-github.png]]
