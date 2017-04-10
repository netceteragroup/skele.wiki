## To publish a release

1. Make sure travis is green on the master branch

2. Setup (once) a [github token](https://github.com/conventional-changelog/conventional-github-releaser#cli)

3. Make sure you are logged into npm with privileges for publishing to the `@girders-elements` scope:

```
$ npm adduser --registry=https://registry.npmjs.org --scope=@girders-elements
```

3. run 

```
$ yarn run release 
```

## If something goes wrong

If publishing to NPM went through, not much you can do except to deprecate the package. If the `conventional-github-releaser` failed you can try to fix the problem and re-run just `yarn run release:github`. 

If the `yarn run release:publish` task failed:

* delete the tag, e.g. `git tag -d v1.0.0-alpha.1`
* if there is a commit created by lerna (usually it just the version in the commit title), do `git reset --hard HEAD^` 

... and you can start from the beginning. :) 
