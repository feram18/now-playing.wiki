1. Head to your [Spotify for Developers Dashboard](https://developer.spotify.com/dashboard/) page and log in using your Spotify account. Sign up if you do not have an account.

2. Click the green `Create an App` button.
<img src="https://github.com/feram18/now-playing/blob/master/assets/img/wiki/StepOne.png" width="75%">

3. Enter an app name & description. This can be whatever you want, make it descriptive so you remember what you're using these credentials for. Click `Create`.
<img src="https://github.com/feram18/now-playing/blob/master/assets/img/wiki/StepTwo.png" width="75%">

4. Click on `Show Client Secret` to reveal your Client Secret.
<img src="https://github.com/feram18/now-playing/blob/master/assets/img/wiki/StepThree.png" width="75%">

5. Click on the green `Edit Settings` button. On the `Redirect URIs` field, enter a URI such as the one in the example below, make sure to use a port that is not being used by another application on your Raspberry Pi. Click `Add`, and finally `Save`.
<img src="https://github.com/feram18/now-playing/blob/master/assets/img/wiki/StepFour.png" width="75%">

6. Now that you have your `Client ID`, `Client Secret`, and `Redirect URI`, you can enter these credentials on your `app.ini` located in the root directory for this project.