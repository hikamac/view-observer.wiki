## Prerequisites
The project requires the following tools:

* Flutter SDK (version 3.10.x or higher)
* Dart SDK (version 3.1.x or higher)
* Recommended editors: Visual Studio Code
* Git

## Setup Instructions
1. **Installing Flutter SDK**

Download and install the Flutter SDK suitable for your operating system from the official Flutter website (https://flutter.dev/docs/get-started/install), ensuring you meet the minimum version requirement of 3.10.x.

2. **Setting Up Dart SDK**

Installing the Flutter SDK automatically installs the Dart SDK, but ensure it meets the minimum version requirement of 3.1.x.

> [!TIP]
> The Dart SDK installed automatically with the Flutter SDK may initially be a version 2.x.x. If so, please separately install a version 3.x.x Dart SDK to meet this project requirements.

3. **Cloning the Project**

Use Git to clone the repository:

```bash
git clone https://github.com/hikamac/view-observer.git

```

4. **Setting Up Your Development IDE**

Install either Visual Studio Code or IntelliJ IDEA. Don't forget to install the Flutter and Dart plugins.

* Visual Studio Code:
Open the Extensions view, search for Flutter, and install it. The Dart plugin will be automatically installed as well.  
* IntelliJ IDEA:
Open IntelliJ IDEA, go to Settings or Preferences > Plugins, find the Marketplace, search for Flutter, and install it. This should also automatically install the Dart plugin.

5. **Fetching Dependencies**

Navigate to the project directory and execute the following command to fetch dependencies:

```bash
flutter pub get
```

6. **Setting Environment Variables**

Given the project utilizes Envied for managing local environment variables, it's essential to set up your local environment accordingly. You will need to create a .env file and define the necessary variables within it. Following this, execute build_runner to generate the required files based on your environment variables.

Steps:
1. Create a `.env` File: In the root directory of your project, create a `.env` file.

2. Define Variables: Inside the `.env` file, list all the necessary environment variables required by the project. An example entry might look like:

```
FIREBASE_API_KEY=your_firebase_api_key
```

3. Execute Build Runner: After setting up the `.env` file, there are two ways to generate the required files:

* Via Command Line: Run the following command in your terminal:

```bash
dart run build_runner build --delete-conflicting-outputs

```
* Using Tasks in Visual Studio Code: If you are using Visual Studio Code, a task for executing build_runner is already configured. You can run this task by following these steps:

  3-1. Open the Command Palette (Ctrl+Shift+P on Windows/Linux, Cmd+Shift+P on macOS).  
  3-2. Type Run Task and select it.  
  3-3. Find and select the `build_runner build` task from the list.

This step is crucial for integrating your environment variables into the application properly.

## Common Workflow in the Development Environment

* Developing New Features: Start by creating a new branch before beginning your work.
* Running Tests: Ensure that related tests pass every time you make changes.
* Code Reviews: Create a pull request and request a review from other contributors.

## References

[Flutter Official Documentation](https://docs.flutter.dev/)  
[Dart Official Documentation](https://dart.dev/guides)

