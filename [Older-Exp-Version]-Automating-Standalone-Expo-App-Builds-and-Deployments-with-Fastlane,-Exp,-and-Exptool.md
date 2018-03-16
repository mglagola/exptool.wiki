**Note:** This article was originally written for `exp@<50.0.0`. If you're using `exp@>=50.0.0`, then please read [this article](https://blog.expo.io/automating-standalone-expo-app-builds-and-deployments-with-fastlane-exp-and-exptool-9b2f5ad0a2cd) instead.

Expo is a fantastic toolset for bootstrapping React Native applications. If you’re an Expo user, you’re likely familiar with Expo’s command-line interface, [exp](https://docs.expo.io/versions/latest/guides/exp-cli.html), which will automate much including building your standalone iOS and Android app binaries. However, it won’t help with deploying those standalone binaries to their associated App Store.

[Exp](https://docs.expo.io/versions/latest/guides/exp-cli.html) and [Fastlane](https://fastlane.tools/) work productively independently; however, to sync these two tools together requires a bridge. This is where [exptool](https://github.com/mglagola/exptool) comes into play.

[Exptool](https://github.com/mglagola/exptool) allows you to do a few simple things with your Expo projects:

* Make sure an existing standalone app is not already in the process of being built.
* Synchronously wait for your standalone app to complete building.
* Download your standalone app from Expo’s server.

*For a full list of exptool features, take a look at the [exptool GitHub repository](https://github.com/mglagola/exptool)*

Below is a tutorial on how to utilize [exp](https://docs.expo.io/versions/latest/guides/exp-cli.html), [Fastlane](https://fastlane.tools/), and [exptool](https://github.com/mglagola/exptool) to automate your standalone app deployments.

### What We’ll Be Doing
We’ll be creating a bash script that will:

1.  Publish your javascript bundle to Expo’s server.
2.  Build your standalone Android app.
3.  Deploy your standalone Android app to the Google Play Store.
4.  Build your standalone iOS app.
5.  Deploy your standalone iOS app to iTunes Connect (Test Flight).

### Prerequisites
This tutorial assumes:

* **[exp is installed](https://docs.expo.io/versions/latest/guides/exp-cli.html)** on your machine **and you have experience using it**.
* **Your standalone Expo app’s credentials for both iOS and Android are stored on Expo’s server**. If you’ve never run `exp build:ios` or `exp build:android` commands before, you'll need to run those commands and make sure to choose the
`Let Expo handle ...` option. [More info on this process here](https://docs.expo.io/versions/latest/guides/building-standalone-apps.html).
* **[Fastlane is installed](https://docs.fastlane.tools/getting-started/ios/setup/#installing-fastlane)** on your machine **and** you have *some* experience using it.
* **[Exptool is installed](https://github.com/mglagola/exptool)** - `npm install -g exptool.`
* **You are using a macOS machine**. It’s possible you can follow this tutorial on another operating system, but you will experience issues with the `fastlane deliver` command as it requires a macOS machine with Xcode installed.

### Getting Started
Let’s get started! We’ll be creating a bash script that you can run locally on your computer. If you have the chops and are using a build server, you can translate the bash script to fit your needs there as well.

I’ll be breaking apart the script into sections in order to walk through each step. At the end of the post, I’ll include a code snippet of the full bash script.

### 1. Creating the Deploy Executable
Within your Expo project directory, create a `deploy` script. You can do this by executing the following commands in your terminal:

```bash
# cd into your Expo project directory
cd <path/to/project>

# create `deploy` file
touch deploy

# make script executable
chmod u+x deploy
```

### 2. Script Setup
Let’s set the script’s env to `bash` and execute `set -e` so if one of our bash commands fail, the script will exit.

```bash
#! /usr/bin/env bash
set -e # exit entire script when command exits with non-zero status
```

Next, we’ll run `npm install`. This is more of a precaution, but a useful guarantee that all of your dependencies are installed. Add the following lines to your `deploy` script:

```bash
# ... preceding step code

# Install dependencies
npm install
```

### 3. Publish to Expo
Now we’ll be publishing our release to Expo, add the following lines to your `deploy` script:

```bash
# ... preceding step code

# Publish `production` release
exp publish --release-channel production --non-interactive
```

Note the `--non-interactive` flag. This is important to include with all `exp` commands as it ensures`exp` won't halt the script with any prompts or questions.

Also, notice the `--release-channel production` flag. Tailor this flag to fit your needs. You can [read more about release channels here](https://docs.expo.io/versions/latest/guides/release-channels.html).

### 4. Building Your Standalone Android App
Now we’re getting to the good stuff! Let’s build our standalone Android app (`.apk` binary).

Add the following to your `deploy` script:

```bash
# ... preceding step code

# Makes sure that there are no standalone app builds in progress.
# Will exit with a non-zero status code if there is an active standalone app build already in progress.
exptool check:status
```

The `exptool check:status` command will check if there is an Android or iOS build already in progress. If your app is already in the process of being built, the command will return a non-zero status code, thus exiting the script entirely. This is a required check as of writing this because Expo only allows one app, per Expo account, to be built at a time.

After our check, we’ll have Expo build our Android app. Add the following to your `deploy` script:

```bash
# ... preceding step code

# Start building standalone android build using `production` release channel
exp build:android --release-channel production --non-interactive
```

If you’ve used `exp` before, you'll know Android builds can take some time and are asynchronous. However, we want to wait for the build to complete so we can download the `.apk` binary and submit it to the Google Play Store.

So we’ll need to add the following to our `deploy` script:

```bash
# ... preceding step code

# Wait for the build to finish, checking its status every 2 mins (timeout is 20 mins)
# Will exit 0 (success) once the build has successfully been built
# Android builds take a little longer in my experience, hence the longer interval and timeout.
exptool wait:build --interval 120 --timeout 1200
 
# Download the artifact to current directory as `app.apk`
exptool download:artifact
```

The `exptool wait:build` will periodically check whether Expo has finished processing the build; from there we'll continue on to the next command, `exptool download:artifact`, which downloads the built binary to the current directory.

### 5. Submitting Your Standalone Android app to the Google Play Store
Next, let’s use `fastlane` to submit and publish our app to the Google Play Store.

**In order to follow this next step, make sure** [you’ve generated a Google Developers Service Account credentials file](https://docs.fastlane.tools/getting-started/android/setup/#setting-up-supply) and downloaded it to your machine.

Once you’ve downloaded your Google Developers Service Account credentials file, you may add the following code snippet to your `deploy` script. **Make sure to supply the correct path for **`--json_key <path/to/json_key.json>`** flag**.

```bash
# Use fastlane to upload your current standalone android build
# Customize this to fit your needs. Take note of env variables. 
# Check out https://docs.fastlane.tools for more info.
fastlane supply --track 'production' --json_key '<path/to/json_key.json>' --package_name "$(exptool android:package)" --apk "app.apk" --skip_upload_metadata --skip_upload_images --skip_upload_screenshots
```

**Note the `--track production`** flag, feel free to set this according to your needs. [More about ](https://docs.fastlane.tools/actions/supply/#parameters)`fastlane supply`[command here](https://docs.fastlane.tools/actions/supply/#parameters).

That’s it for automating standalone Expo Android builds and deployments! Let’s move on to iOS.

### 6. Building Your iOS Standalone App
The iOS build process is nearly identical to Android. I won’t bore you with a reiteration of what each line does. If you need any help or have questions about a specific command, look for the identical command in step #4.

Add the following to your `deploy` script:

```bash
# ... preceding step code

# Makes sure there are no standalone app builds in progress.
# Will exit with a non-zero status code if there is an active standalone app build already in progress.
exptool check:status

# Start building standalone android build using `production` release channel
exp build:ios --release-channel production --non-interactive

# Wait for the build to finish, checking its status periodically
# Will exit 0 (success) once the build has successfully been built
exptool wait:build # using default interval & timeout

# Download the artifact to current directory as `app.ipa`
exptool download:artifact
```

That’s pretty much it. Now we just need to upload the `.ipa` binary to iTunes Connect.

### 7. Submitting Your Standalone iOS app to iTunes Connect
Finally, let’s add `fastlane deliver` command to our `deploy` script to upload our `.ipa` binary to iTunes Connect.

**Note:*** This Fastlane command can be run only on a macOS machine with Xcode installed.*

You’ll need to set the following environment variables in order to skip Fastlane’s iTunes Connect username-and-password prompt:

* `DELIVER_USERNAME` - your iTunes Connect username.
* `DELIVER_PASSWORD` - your iTunes Connect password.

You can set these environment variables in your `~/.bash_profile` (if you use bash) or in the script using `export` command.

```bash
# ... preceding step code

# [Optional] See comment above this code snippet to decide
# if you would like to follow this route.
# export $DELIVER_USERNAME=<your-itunes-connect-username>
# export $DELIVER_PASSWORD=<your-itunes-connect-password>

# Use fastlane to upload your current standalone iOS build to test flight on iTunes Connect.
fastlane deliver --verbose --ipa "app.ipa" --skip_screenshots --skip_metadata
```

### Wrapping Up
That’s it! All you need to do now is run `./deploy` and leave your computer on. Feel free to grab a coffee, go on a run, play pool, work on yourself, read, meditate, or start working again. Some things you won't have to do include: waiting for commands to finish so you can execute more commands, or manually uploading iOS and Android binaries.