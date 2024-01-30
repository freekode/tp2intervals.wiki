How to release a version
1. Merge all code to `main` branch
2. Update version in `build.gradle.kts`
3. Create a tag with format `v<version from gradle>`
4. Push code and tag to `main` branch. Automatically, a new docker image will be created and pushed to the registry. Drafted release will be created with jar artifact
5. Publish drafted release