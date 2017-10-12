Steps to upgrade Ember, Ember-CLI, and all addons. First read the [Ember-CLI release docs](https://github.com/ember-cli/ember-cli/releases)

Install the latest version of Ember CLI
```bash
yarn global upgrade ember-cli  # upgrade the global CLI
yarn add -D ember-cli          # upgrade the app CLI
```

Remove temp directories, and re-install dependencies:
```bash
rm -rf node_modules dist tmp && 
  yarn
```
## Using ember-cli-update

This will update your app or addon to the latest Ember CLI version. It does this by grabbing your current installed Ember CLI version and looking up the latest version, then applying a diff of the changes needed to your project. Your project files will only get modified if they were changed in the by Ember CLI between versions, and it will only change the section necessary, not the entire file.

```bash
ember update
```

This is different from the `ember init` command. That command tries to reset your project back to a brand new project. It removes all your changes and additions.


## Official Way

Runs the new project blueprint on your projects directory. Please follow the prompts, and review all changes (tip: you can see a diff by pressing d).
```bash
ember init
```

`ember-cli` will now run you through all of the files that it thinks need to be changed and ask you a binary question: do you want to overwrite this file or skip it and not do anything to it at all?

However, most of the time you will actually want to merge your old file with the new CLI file.

## Deprecations

Use the [deprecation-workflow](https://github.com/mixonic/ember-cli-deprecation-workflow) to resolve any deprecations.
