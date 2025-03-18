# Local Development Setup for OpenAPI

The TC API artefact (which contains the OpenAPI generated models and API controllers) is published to Maven Central and imported as a dependency in the service project (this project). This means that, under normal circumstances, there's no need to build the artefact locally—the service automatically picks up the released version. However, for local iterative development and testing of API spec changes, we use a SNAPSHOT version published to our local Maven repository.

## Workflow

### 1. Regular Workflow (Using Maven Central)
- **Artefact Publication:** The API specification project publishes its artefact to Maven Central.
- **Dependency Declaration:** The service project includes the dependency in its `build.gradle` as follows:
  ```groovy
  dependencies {
      implementation "io.github.sadatmalik:tc-api-spec:1.0.1"  // Stable release version
      // ... other dependencies
  }
  ```
- **Usage:** In this setup, the service picks up the released API artefact from Maven Central without any additional local build steps.

### 2. Local Iterative Development
When actively developing the API spec and making iterative changes, you might want to test these changes immediately in your service. To do so:

1. **Publish to Local Maven Repository:** In the API _specification_ project, set the version to a SNAPSHOT (e.g., `1.0.2-SNAPSHOT`) and run:
   ```bash
   ./gradlew openApiGenerate
   ./gradlew publishToMavenLocal
   ```
   These commands generate the OpenAPI models and controllers, and then builds and publishes the snapshot artefact to your local Maven repository (typically located at `~/.m2/repository`).

2. **Configure the Service Project:**  
   Add `mavenLocal()` as a repository in your service project’s `build.gradle` file:
   ```groovy
   repositories {
       mavenLocal()  // Look in the local Maven repository first
       mavenCentral()
   }
   ```

3. **Declare the Dependency:**  
   In your service project, declare the dependency using the SNAPSHOT version:
   ```groovy
   dependencies {
       implementation "io.github.sadatmalik:tc-api-spec:1.0.2-SNAPSHOT"
       // ... other dependencies
   }
   ```

4. **Development Cycle:**  
   - Make changes in the API spec project.
   - Run `./gradlew publishToMavenLocal` to update the SNAPSHOT artefact.
   - Build and run your service project—-the updated artefact will be resolved from your local Maven repository.

5. **Transition to a Stable Release:**  
   Once you’re satisfied with your changes:
   - Update the version in the API spec project to a non-SNAPSHOT version (e.g., `1.0.2`).
   - Publish the artefact to Maven Central.
   - Update the dependency in the service project to the new stable version.

