[![GitHub license](https://img.shields.io/badge/license-Apache%20License%202.0-blue.svg?style=flat)](https://www.apache.org/licenses/LICENSE-2.0)

# Video Speed Toggle

Take control of your media. Automatically play every video and podcast at your preferred pace. No more manual toggling, just set your default speed once and enjoy a seamless, faster browsing experience on YouTube, Netflix, Spotify, and beyond.

## Building

Use the Gradle wrapper (`./gradlew`)

- Run `./gradlew jsBrowserDistribution` to build

## Development

- Install `web-ext` via brew: `brew install web-ext`
- Run `./gradlew jsBrowserDistribution --continuous` to build and watch for code changes
- Run `web-ext run --source-dir build/dist/js/productionExecutable` to install the extension in Firefox
  - For Chrome, add the parameter `--target chromium`
  - For Edge/Opera/Brave, specify the path with the parameter `--chromium-binary "/Applications/Microsoft Edge.app/Contents/MacOS/Microsoft Edge"`