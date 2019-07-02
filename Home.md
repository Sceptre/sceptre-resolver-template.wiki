# How to use

How to use the resolver-template repo.

1. Select the "Use this template" option from GitHub, or clone.

2. Edit `setup.py` constants

`RESOLVER_NAME = 'resolver'`

- The package name of your resolver - will also be the repository name. For example, `aws-secrets-resolver` will be published on PyPi as `aws-secrets-resolver` and on GitHub as `https://github.com/sceptre/aws-secrets-resolver`.

**IMPORTANT: Your RESOLVER_NAME needs to be unique in order to deploy to PyPi. We recommend you prefix with `sceptre-*`.**


`RESOLVER_MODULE_NAME = 'resolver.resolver'`

- There is no real need to change this value unless you restructure the resolver module. If you don't know what you are doing leave this as it is.

`RESOLVER_COMMAND_NAME = 'custom_resolver'`

- This is what you will type to call your resolver in your Sceptre project and will start with an `!`. For example, our `aws-secrets-resolver` could have a command such as ``aws_secrets`. Words should be separated by an underscore. In our Sceptre stack we would then call `!aws_secrets` for our example resolver.


`RESOLVER_CLASS = 'CustomResolver'`

- The resolver template comes with a class `CustomResolver` in `resolver/resolver.py`. You can choose to name this what you like but you can also leave it as `CustomResolver`.



`RESOLVER_DESCRIPTION = ''`

- Here you should set a one line summary of your resolver.


`RESOLVER_AUTHOR = 'Sceptre'`

- You can change this value to your name. If there are multiple authors then use a single string with comma separated names. For example, `RESOLVER_AUTHOR = 'Joe Blogs, Jane Blogs' 


`RESOLVER_AUTHOR_EMAIL = 'sceptre@cloudreach.com'`

- You can leave this set to the default value. Alternatively, if you want to provide your email change this value.

`RESOLVER_URL = 'https://github.com/sceptre/{}'.format(RESOLVER_NAME)`

- By default your repository will be published on our GitHub org with the resolver name as the repo name. If this is going to be different then change this value.

3. In order to benefit from CICD - automatic code quality checking and deployment to PyPi we need to add your project to CircleCI. [Please raise an issue](https://github.com/Sceptre/sceptre-resolver-template/issues/new) and we will get your project added.

# Testing

We have included a basic testing set up for you. You will need to unit test your code so remember to update `tests/...`.

# Releasing

1. Update the CHANGELOG.md with what has changed (see the example in the CHANGELOG comments).
2. In your virtualenv run `bumpversion --dry-run --verbose patch|minor|major`. You will see that the version number will be updated, a commit is made for the version update and a new git tag will be created.
3. If you are happy with the dry run then execute `bumpversion patch|minor|major`.
4. Push the commit with `git push`.
5. When the build for the above step is complete push the tag `git push origin vX.Y.Z` this will trigger a release build which will deploy to PyPi.
