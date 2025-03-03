The following outlines the process for deploying new versions of this framework. After merging the relevant PRs:

1. Bump all versioned namespaces to the new plugin version number, i.e. `v5_5_4`
    - Be sure to also bump those found in `/tests`
    - Update the composer autoload namespaces in `composer.json`
    - Do a search and ensure no instances of the previous namespace are present
    - Do a search for `x.y.z` and replace them for the new version number
1. Bump the `SV_WC_Plugin::VERSION` constant to the new version
1. Bump the `composer.json` version number. There is no need to run `composer update` to update the `composer.lock` file because the package version is not include in that file.
1. Bump the `package.json` version number using `npm version --no-git-tag-version --allow-same-version {version}`. This will update the version number in the `package.json` and `package-lock.json` files without updating any of the dependencies.
1. Bump the `SV_WC_Framework_Plugin_Loader::FRAMEWORK_VERSION` constant. This is only used by implementing plugins, but it's good to keep it up to date
1. Update `/woocommerce/changelog.txt` with the final date and version
1. Run `npm run build` to compile assets and generate an updated POT file
1. Run the test suites and confirm they are passing
    - `./vendor/bin/phpunit`
    - `codecept run integration`
    - `codecept run acceptance`
1. Commit with a message of `Version {version number}`
    - Wait until all the checks have passed like the ones executed by Travis CI
1. Confirm that the automated tests pass ✅
1. Copy the bullet points of the version's changelog entry
1. Create a [new release](https://github.com/skyverge/wc-plugin-framework/releases/new)
    - Name the tag the plain version number (no `v` or other prefix)
    - Name the release with the `v` prefix
    - Paste in the changelog entries as the description
1. Update the [Upgrade-guide](https://github.com/skyverge/wc-plugin-framework/wiki/Upgrade-guides)

## Common issues

### Issues while running `npx run build`

1. `Could not find an option named "sourcemap"`
    - Install [Ruby](http://www.rubyinstaller.org)
    - Run `gem install sass`
1. `parcel: not found`
    - Install [parcel](https://parceljs.org/getting_started.html)
1. `.../wc-plugin-framework/woocommerce/payment-gateway/assets/js/frontend/sv-wc-payment-gateway-google-pay.js: Invalid Version: undefined`
    - Open the `.js` file
    - Add the following snippet to the top of the file
        ```javascript
        /**
         * Version 5.10.5
         */
        ```
    - Run the `npx run build` again
    - Rollback the changes to the `.js` file