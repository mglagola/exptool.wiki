The following yaml uses [exp](https://docs.expo.io/versions/latest/guides/exp-cli.html) and [fastlane](https://fastlane.tools). The script is setup so:

* Every push to master builds dependencies.
* Every new git tag builds and publishes standalone apps to google play or itunes connect.

You'll also need to set the appropriate [env variables on GitLab for your project](https://docs.gitlab.com/ce/ci/variables/README.html#secret-variables). Environment variables used are:

* `EXPO_USERNAME`
  * Your project's associated expo username.
* `EXPO_PASSWORD`
  * Your project's associated expo password.
* `JSON_KEY_DATA`
  * Data referring to your Google Developers Service Account (required for `fastlane supply`).
  * [Setup tutorial](https://docs.fastlane.tools/actions/supply/#setup).
* `ITC_EMAIL`
  * Your email associated with your [iTunes Connect](https://itunesconnect.apple.com/) account.
* `FASTLANE_PASSWORD`
  * Your password associated with your [iTunes Connect](https://itunesconnect.apple.com/) account.
  * Not accessed directly in the following yaml, but is required for `fastlane deliver` if you want to skip the password prompt which is necessary for CI/CD.

**Note:** `fastlane deliver` command will only work on macOS.

```yaml
after_script:
  - exp logout

cache:
  untracked: true
  key: "$CI_COMMIT_SHA"
  paths:
    - node_modules/

stages:
  - setup
  - publish_production
  - deploy_android_google_play
  - deploy_ios_test_flight

setup:
  stage: setup
  script:
    - npm install
  only:
    - master
  tags:
    - mac # tag associated with mac gitlab-runner

publish_production:
  stage: publish_production
  script:
    - exp login -u $EXPO_USERNAME -p $EXPO_PASSWORD --non-interactive
    - exp publish --release-channel production --non-interactive
  only:
    - tags
  tags:
    - mac # tag associated with mac gitlab-runner

deploy_android_google_play:
  stage: deploy_android_google_play
  script:
    - exp login -u $EXPO_USERNAME -p $EXPO_PASSWORD --non-interactive
    - exptool check:status
    - exp build:android --release-channel production --non-interactive
    - exptool wait:build --interval 120 --timeout 1200
    - exptool download:artifact
    - fastlane supply --package_name "$(exptool android:package)" --apk "app.apk" --json_key_data "$JSON_KEY_DATA" --skip_upload_metadata --skip_upload_images --skip_upload_screenshots
  only:
    - tags
  tags:
    - mac # tag associated with mac gitlab-runner

deploy_ios_test_flight:
  stage: deploy_ios_test_flight
  script:
    - exp login -u $EXPO_USERNAME -p $EXPO_PASSWORD --non-interactive
    - exptool check:status
    - exp build:ios --release-channel production --non-interactive
    - exptool wait:build
    - exptool download:artifact
    - fastlane deliver --verbose --ipa "app.ipa" --username "$ITC_EMAIL" --skip_screenshots --skip_metadata
  only:
    - tags
  tags:
    - mac # tag associated with mac gitlab-runner
```
