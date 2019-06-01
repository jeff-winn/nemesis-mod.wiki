# Installation

To setup your development environment you'll need to download the following tools:

- Visual Studio Code - https://code.visualstudio.com/
- Arduino IDE - https://www.arduino.cc/en/Main/Software

# Setting up VS Code

You will also need to install some extensions within VS Code to edit and work with the Arduino toolset.

1. Open the Extensions tab in the Side Bar
2. Search in the Marketplace for the extensions listed in the README.md document on project home page.
3. Reload VS Code (if prompted)
4. From the command palette search for Arduino Board Manager
    - Install the board manager packages listed in the README.md document on the project home page.
5. From the command palette search for Arduino Library Manager
    - Install the libraries listed in the Dependencies section of the README.md document on the project home page.

# Workstation specific changes
The project was built on Windows 10, as such there are a couple settings that will need to be updated for Mac and Linux workstations for the C++ language server to find the header files for the Arduino variant being used.

Within the .vscode/c_cpp_properties.json file update the env/librariesPath and env/arduinoDataPath variables to the location where these files are stored on your workstation.