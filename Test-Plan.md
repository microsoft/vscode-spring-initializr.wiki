# Generate a Maven Project

1. Open VS Code without opening any folder.
1. Open `Command Palette`, execute command `Spring Initializr: Generate a Maven Project`.
1. Input a invalid `Group Id`, verify:
    1. It doesn't pass the validation.
1. Input a valid `Group Id`, e.g. `com.microsoft.example`, press `<Enter>`.
1. Input a invalid `Artifact Id`, verify:
    1. It doesn't pass the validation.
1. Input a valid `Artifact Id`, e.g. `sample-artifact`, press `Enter`.
1. Select some dependencies, verify:
    1. Selected dependency is entitled by a check mark, and is placed ahead of the dependency list.
    1. Can cancel the selection by pressing `<Enter>` on a selected dependency.
    1. The first entry is `Selected # dependency(ies)`, and `#` is the number of seleted entries.
1. Press `<Enter>` on `Selected # dependency(ies)`, verify:
    1. It pops up a directory-selection dialog.
1. Choose a target folder, verify:
    1. During generating, it shows process in status bar.
    1. After the process disappear, it shows a information message box on the top.
1. Click `Open it`, verify:
    1. It opens the project in current window.
1. Open `pom.xml` in root folder, verify:
    1. `Group Id` and `Artifact Id` are correct.
    1. Selected dependencies are added under `<dependencies>` tag.
1. Verify the folder structure is organized as `Group Id`.

# Generate a Maven Project

Same steps with above, but using command `Spring Initializr: Generate a Gradle Project`.

After that, verify `build.gradle` instead of `pom.xml`.



