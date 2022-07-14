# IDE

For development the Eclipse Java IDE is being used, available from the AURs as `aur/eclipse-java`.

# Build Tool

[Gradle](https://gradle.org/) is the build tool that is being used for the Opt4J/OpenDSE DSE.

# IDE Integration

The [build.gradle](https://github.com/alxhoff/TensorDSE/blob/master/Opt4J%20DSE/OptimizationTensorflow/build.gradle) file is the file specifying the dependencies for the build and it can be integrated into Eclipse to replace the default build method.

## Importing Project

To use Gradle, one must import the project as a Gradle project when importing into Eclipse. 

`file->import->Gradle->Existing Gradle Project`

select the [`Opt4J DSE->TensorDSE`](https://github.com/alxhoff/TensorDSE/tree/master/Opt4J%20DSE/TensorDSE) folder and then `Open`.

Click `Finish` on import wizard and the project should then be imported and ready to go.

## Building

After importing one must run `gradle init` build task. In the bottom `Gradle Tasks` window one should be able to see `Opt4J DSE->build setup->init`, double clicking this will run the `gradle init` build task. After this right clicking on the `Opt4J DSE` folder and selecting `Run Default Gradle Tasks` one should be able to build the `Opt4J DSE` project.