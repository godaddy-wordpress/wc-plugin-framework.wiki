This outlines the process for:

- You have a new branch fixing a bug or adding a feature.
- You want to test this in an impacted plugin before the branch/PR gets merged (and before a new release is shipped).

## Steps

1. Ensure a new release branch exists (see [Prepping the release branch](https://github.com/godaddy-wordpress/wc-plugin-framework/wiki/Deploying-new-versions#prepping-the-release-branch)).
2. Ensure your PR is branched off the release branch. For the sake of these instructions, let's say your branch name is `fix-something`
3. Edit the `composer.json` file in your plugin. You'll have an entry something like this: `"skyverge/wc-plugin-framework": "6.2.4"`
4. Change that `"6.2.4"` (or whatever version) to this template: `"dev-{BRANCH NAME} as {NEXT VERSION NUMBER}"` . Real example: `"skyverge/wc-plugin-framework": "dev-fix-something as 6.2.5"`
5. Run `composer update skyverge/wc-plugin-framework` . This will update the framework within your plugin to your branch's version. You may now test the branch.
6. Ensure you do not ship your plugin with that temporary dev version in place. Once the framework release has been created, edit it back to `"skyverge/wc-plugin-framework": "NEW VERSION HERE"` and run `composer update skyverge/wc-plugin-framework` again.