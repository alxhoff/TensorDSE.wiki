# Build Tool

[Gradle](https://gradle.org/) is the build tool that is being used for the Opt4J/OpenDSE DSE.

## Creating Wrapper

From the `Mapping DSE` folder run `gradle6 wrapper` to create the wrapper binary `gradlew`.

# IDE Integration

## VS Code

Please note [this](https://wiki.archlinux.org/title/Visual_Studio_Code#Extensions_support) if installing from the AURs. One will also need to install `aur/code-marketplace`.

### Java Extension Pack

Click the Extensions view on the left hand side or press `Ctrl+Shift+X`. Search for and install `Extensions Pack for Java` and `Gradle Tasks`.

### Opening Project

Firstly open the [`Mapping DSE`](https://github.com/alxhoff/TensorDSE/tree/master/Mapping%20DSE) folder from `File->Open Folder`.

### Building project

On the left select the `Gradle` Elephant, then navigate to `TensorDSE->build->build`.

### Debugging

Click `Debug Java` in the top right corner from the little drop down menu.

## Eclipse IDE

For development in the Eclipse Java IDE is being used, available from the AURs as `aur/eclipse-java`.

The [build.gradle](https://github.com/alxhoff/TensorDSE/blob/master/Opt4J%20DSE/OptimizationTensorflow/build.gradle) file is the file specifying the dependencies for the build and it can be integrated into Eclipse to replace the default build method.

### Importing Project

To use Gradle, one must import the project as a Gradle project when importing into Eclipse.

`file->import->Gradle->Existing Gradle Project`

select the [`Mapping DSE->TensorDSE`](https://github.com/alxhoff/TensorDSE/tree/master/Mapping%20DSE/TensorDSE) folder and then `Next`.

Select `Override workspace settings` and then set the `Specific Gradle Version` to `6.9`

Click `Finish` on import wizard and the project should then be imported and ready to go.

### Building

Use the `Gradle Tasks` menu

## (Neo)vim

### Dependencies
```sh
# editor, java and build system
sudo pacman -S nvim gradle jdk-openjdk
```

```sh
# java eclipse language server (AuR)
paru -S jdtls
```

### Configuration

1. Add `java` to your [treesitter](https://github.com/nvim-treesitter/nvim-treesitter) configuration.
2. Add `java lsp` to your [nvim-lsp](https://github.com/neovim/nvim-lspconfig) configuration.

### Debugger
A bit confusing because java is so painful, but it is what it is.
```sh
# needed to build java-debug binary
sudo pacman -S maven

TODO, lots of steps, will document later

```
