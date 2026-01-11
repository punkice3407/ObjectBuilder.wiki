# Compiling Object Builder (Windows)

This guide describes how to set up the environment and compile the Object Builder project using the **Apache Flex SDK** combined with the latest **Adobe AIR SDK** from HARMAN.

## Prerequisites

Before starting, ensure you have the following tools installed:

### 1. Java Development Kit (JDK)
*   **Version**: Java SE Development Kit 17.0.12 or newer.
*   **Download**: [Oracle JDK](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html).
*   **Setup**: Ensure the `JAVA_HOME` environment variable is set to your JDK installation path.

### 2. Apache Ant
*   **Download**: [Apache Ant Binary Distributions](https://ant.apache.org/bindownload.cgi)
*   **Setup**: Extract the archive and add the `bin` directory from Ant to your Windows `PATH` environment variable.

### 3. Visual Studio Code
*   **Download**: [VS Code Website](https://code.visualstudio.com/)
*   **Extension**: Install the **ActionScript & MXML** extension (author: Bowler Hat LLC / Josh Tynjala).

---

## SDK Preparation (Flex + Harman AIR)

We will use the method of merging the Apache Flex SDK with the Harman AIR SDK.

### Step 1: Downloads
Download the following components:

1.  **Apache Flex SDK** (Binary Distribution):
    *   [Download from Apache Flex](https://flex.apache.org/download-binaries.html)
    *   Click on the binary distribution link (e.g., `apache-flex-sdk-4.16.1-bin.zip`).

2.  **AIR SDK for Flex Developers**:
    *   [Download from Harman AIR SDK](https://airsdk.dev/docs/basics/getting-started)
    *   **IMPORTANT**: You must click the button labeled **"Download for Flex"** in **Windows > Manual** tab (this version strictly excludes the ActionScript compiler, avoiding conflicts).

3.  **Installer Script**:
    *   [harman-installer.xml](https://raw.githubusercontent.com/joshtynjala/setup-apache-flex-action/master/harman-installer.xml)
    *   Save this file to your computer.

### Step 2: Merging SDKs
1.  **Extract Flex SDK**: Extract the Apache Flex SDK `.zip` to a new folder.
2.  **Rename Folder**: Rename the folder to include the versions for clarity.
    *   *Example*: `apache-flex-4.16.1-air-51.2` (replace `51.2` with your downloaded AIR version).
3.  **Copy AIR SDK**: Copy the downloaded AIR SDK `.zip` file into the **root** of this new folder. **Do not extract the zip file yourself.**
4.  **Copy Script**: Copy the `harman-installer.xml` file into the same root folder (e.g., `apache-flex-4.16.1-air-51.2`).
5.  **Run Installer**:
    *   Open a terminal (Command Prompt or PowerShell) inside this folder.
    *   Run the following command (replace `51.2` with your specific AIR SDK version):
        ```powershell
        ant -f harman-installer.xml -Dair.sdk.version=51.2
        ```
6.  **Verify**: Wait for the `BUILD SUCCESSFUL` message.
    *   You can now delete the AIR SDK `.zip` file and `harman-installer.xml`.

---

## Project Configuration

Add the following to your `.vscode/settings.json` file. **Make sure to replace the path with your own SDK root folder location:**

```json
{
    "as3mxml.sdk.framework": "c:\\apache-flex-4.16.1-air-51.2"
}
```


## Compiling and Running

The project uses `asconfig.json` for build configuration.

### Build (Release)
**Certificate Generation**
Before building, you must generate a certificate (`.p12`).

Generate it using this command:
```bash
adt -certificate -cn YOUR_NAME 2048-RSA object_builder.p12 YOUR_PASSWORD
```
Example:
```bash
adt -certificate -cn punkice3407 2048-RSA object_builder.p12 123456789!
```
Copy the newly created `object_builder.p12` file into the source folder.

**Building**
To create a Windows release (captive runtime):
1.  Run **Terminal > Configure Default Build Task...**.
2.  Select **Adobe AIR: package Windows release (captive runtime)**.
3.  Run the build task (`Ctrl + Shift + B`).
4.  **Enter Password**: The terminal will prompt you for the certificate password. Type it and press Enter (**Note: characters will not be visible while typing**).

The output will be generated in the `bin` directory.

### Debug
To debug the application, you need the **Debugger for SWF** extension in VS Code.

1.  **Compile Debug**:
    *   Command Palette (`Ctrl+Shift+P`) > `Tasks: Run Task` > **ActionScript: compile debug - asconfig.json**.
2.  **Launch Configuration**:
    *   Add the following to your `.vscode/launch.json`:
    ```json
    {
        "version": "0.2.0",
        "configurations": [
          {
            "type": "swf",
            "preLaunchTask": "ActionScript: compile debug - asconfig.json",
            "request": "launch",
            "name": "Launch SWF"
          }
        ]
    }
    ```
3.  **Start Debugging**:
    *   Go to **Run and Debug** (`Ctrl + Shift + D`).
    *   Select **Launch SWF**.
    *   Press `F5`.

---

## Troubleshooting

*   **"Modified timestamps" error**: If you encounter errors about modified timestamps after an update, delete the `bin-debug` folder and rebuild.
*   **Java Errors**: If the build fails with Java errors, ensure you are using a compatible JDK (JDK 17 or JDK 11 are recommended).

