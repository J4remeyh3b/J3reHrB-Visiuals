# J3reHrB Visiuals

A client-side Fabric mod project for **Minecraft 1.21.11**.

## Current prototype

- Opens the visual menu with **Right Shift**.
- Purple/pink dashboard with Textures, Extras and PvP sections.
- Uses Minecraft's vanilla texture assets for item thumbnails, including the real obsidian texture.
- Client-side menu; it does not change server gameplay.

## Requirements

- Java 21
- Git
- Gradle 8.14 or newer (or add the Gradle Wrapper)

## Build locally

From the repository root:

```bash
gradle build
```

The mod JAR will be generated in `build/libs/`.

## Upload to GitHub

1. Create a new empty repository on GitHub.
2. Extract this ZIP.
3. Upload the **contents** of this folder (not the ZIP itself) to the repository.
4. Commit the files.
5. Open the **Actions** tab to see the automatic build.

You can also push with Git:

```bash
git init
git add .
git commit -m "Initial J3reHrB Visiuals project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Replace the URL with your own GitHub repository URL.

## GitHub Actions

The workflow in `.github/workflows/build.yml` builds the project and uploads the JAR as an artifact.

## Development status

This is an initial source prototype, not a finished implementation of every feature shown in the reference video. Texture application, full settings screens, persistence, search/import, and complete click handling still need implementation and in-game testing.
