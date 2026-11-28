name: Build Athkari APK
on:
  workflow_dispatch:
  push:
    paths:
      - 'AthkariAndroid-project.zip'
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - name: Extract Android project
      run: unzip -o AthkariAndroid-project.zip
    - uses: actions/setup-java@v4
      with:
        distribution: temurin
        java-version: '17'
    - uses: gradle/actions/setup-gradle@v4
    - name: Build debug APK
      run: gradle -p AthkariAndroid assembleDebug
    - uses: actions/upload-artifact@v4
      with:
        name: athkari-apk
        path: AthkariAndroid/app/build/outputs/apk/debug/*.apk


