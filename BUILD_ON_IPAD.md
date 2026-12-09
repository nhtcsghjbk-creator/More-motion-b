# Build More Motion on GitHub (iPad-friendly)

This archive adds a GitHub Actions workflow to the original More Motion source.
It builds with Java 21 and Gradle 8.14.3, then publishes the JAR as a downloadable
workflow artifact.

## Steps

1. Sign in or create an account at https://github.com.
2. Create a new **public** repository (for example, `more-motion-build`). A private
   repository also works if your GitHub account allows Actions.
3. On the repository page, choose **Add file → Upload files**.
4. Extract this ZIP on your iPad first, then upload the contents of the
   `more-motion` folder (including the hidden `.github` folder). If GitHub's
   mobile upload flow does not show hidden folders, use GitHub's web interface
   in Safari with **Request Desktop Website**.
5. Commit the uploaded files.
6. Open the repository's **Actions** tab. The workflow named **Build More Motion**
   should start automatically after the commit. If it does not, open that workflow
   and tap **Run workflow**.
7. Open the completed run, scroll to **Artifacts**, and download
   `more-motion-fabric-1.21.11-beta-0.1`. Unzip that artifact to get the `.jar`.

## Notes

- This is a build workflow, not a precompiled JAR. GitHub performs the compilation.
- The source targets Minecraft Java 1.21.11, Fabric, and Java 21.
- The uploaded artifact is retained by GitHub for 14 days.
- GitHub may ask you to verify your account or enable Actions.
