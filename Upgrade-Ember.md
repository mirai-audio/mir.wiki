Steps to upgrade Ember. First read the [Ember-CLI release docs](https://github.com/ember-cli/ember-cli/releases)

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

Runs the new project blueprint on your projects directory. Please follow the prompts, and review all changes (tip: you can see a diff by pressing d).
```bash
ember init
```

`ember-cli` will now run you through all of the files that it thinks need to be changed and ask you a binary question: do you want to overwrite this file or skip it and not do anything to it at all?

However, most of the time you will actually want to merge your old file with the new CLI file.


