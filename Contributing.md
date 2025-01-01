# Contributing to LabNex

Please take a few minutes to read this document to make the process of contribution more easy and healthy for all involved.

### Before starting anything
> **Be polite and gentle while commenting or creating new issues to maintain a healthy environment in which __everyone__ is able to feel comfortable.**

### Issues and Reports
Before creating an issue please take a moment and search the repository issues (open/closed) to avoid duplicate issues either it's a bug or feature.
In case you want to submit a bug report, please provide as many details as possible to better debug the problem. The important part is how to reproduce the bug and steps to reproduce are appreciated.<br><br>
**Note:** Please contact the project directly via [email](mailto:hello@labnex.app) if you have to share sensitive and security related details.
<br>

### Pull Requests
Patches, enhancements and features are always welcome.
The PR should focus on the scope of work and avoid many unnecessary commits.
Please provide as much detail and context as possible to explain the work submitted.

**Please ask if you are not sure about the scope of work to be submitted to avoid waste of time spent on the work.** (Submit an issue, __before__ submitting a PR)

**How to submit a PR (Pull Request)**  
1. Fork this repository.
2. Clone the forked repository from your namespace to your local machine.
3. Create a new branch and work on your feature, enhancement or patch.
4. Push your commits to your forked version.
5. You can now create a PR using the web interface against **main** branch.

**Note: Don't forget to run `./gradlew :app:spotlessApply` to format the code before creating the PR or submitting commits.**

For more information, click [here](http://makeapullrequest.com/).

### Models

LabNex uses the **Generate Pojo from JSON** plugin in Android Studio, which helps create models effortlessly. It is recommended to use this plugin by taking the output JSON from the API endpoint as a sample.  

Make sure to select **GSON** as the framework.  
You can format the rest by referring to [this example](https://github.com/labnex/LabNex/blob/main/app/src/main/java/com/labnex/app/models/issues/Issues.java).

### Translation strings
To add new strings to the app, simply add them to the **en** strings file. The rest of the translations will be managed by Crowdin.

**IMPORTANT:** By submitting PR, you agree to allow LabNex to license your work under the same license as that used by LabNex.