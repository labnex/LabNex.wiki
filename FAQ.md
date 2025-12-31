# FAQ

## What is LabNex?
LabNex is an Android app designed for GitLab, enabling you to manage your projects effortlessly while on the go, ensuring productivity even when you're away from your desk.

## Is it free and open-source?
Yes, the source code is available <a href="https://github.com/labnex/LabNex" target="_blank" class="text-orange-500">here</a>. To support ongoing development, the Play Store version is paid, but you can download the app for free from F-Droid or as an APK.

### Does LabNex support HTTP-only connections?
**No**, LabNex exclusively supports HTTPS connections to GitLab instances, ensuring secure communication and data transfer. If you want to build from source, see the [documentation](https://github.com/labnex/LabNex/wiki/HTTP%E2%80%90only-connections) to enable HTTP connections.

## Does LabNex support self-signed certificates?
**Yes**, starting from version **7.0.0**, LabNex supports self-signed certificates.

1. Install the certificate on your Android device using [Google's official guide](https://support.google.com/pixelphone/answer/2844832?hl=en).
2. LabNex will trust user-installed certificates.

*Note: Menu wordings may vary across devices (e.g., "Credential store" instead of "Encryption & credentials").*  
[Pull Request](https://github.com/labnex/LabNex/pull/118)

## I want to try the latest build(APK) from main branch.
Sure, you can download the source code and compile it on your system. If that's not the case, you can request an APK.

## What GitLab version I need?
For better app compatibility, we suggest to use/install GitLab 16.6 or above.

## I want to help translate it to my language.
That's great to hear. We use [Crowdin](https://crowdin.com/project/labnex/) for translation.

## I have problem using LabNex.
Please go through the issues (open and closed) and see if someone already had a similar issue like you and have a possible solution or workaround. If no one has opened an issue for it, please report it to debug the issue.

## How can I support the app?
To support the app, you can purchase the <a href="https://play.google.com/store/apps/details?id=com.labnex.app.premium" target="_blank" class="text-orange-500">Play Store version</a>, become a <a href="https://crowdin.com/project/labnex" target="_blank" class="text-orange-500">Patron</a>.

## A general question: Is there a possibility of moving to GitLab at some point?
Maybe, but this hasn't been decided yet. We plan to stay on GitHub for now.