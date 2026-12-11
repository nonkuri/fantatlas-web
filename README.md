# Fantatlas

[日本語](README.ja.md)

Fantasy map editor. This repository contains built web distribution files only.
The original source code and development history are not included.

To start right away, open [Fantatlas Web](https://nonkuri.github.io/fantatlas-web/) in your browser.

Fantatlas is proprietary software. All rights reserved.
Third-party components retain their respective licenses; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
Maps and data created by users belong to their respective users.

## Run a downloaded release

The GitHub release archives labeled `Source code (zip)` and `Source code (tar.gz)` contain the built web app for that release. You need Python 3 to run it locally.

1. Extract the archive and rename the folder containing `index.html` to `fantatlas-web`.
2. Open PowerShell or a terminal in the parent folder of `fantatlas-web` and run the command for your operating system.

   - Windows `python -m http.server 8000 --bind 127.0.0.1`
   - macOS or Linux `python3 -m http.server 8000 --bind 127.0.0.1`

3. Open [http://127.0.0.1:8000/fantatlas-web/](http://127.0.0.1:8000/fantatlas-web/) in your browser. Press `Ctrl+C` in the terminal to stop the server.

The app needs to be served over HTTP at `/fantatlas-web/`.

## Make a map

1. Open the Fantatlas web app and choose **Create a new world…**.
2. Name the project and choose a scale. To try a small example, select **Single island** and set the cell count to 4,000. Check the preview before generating the world.
3. Use **Map language settings** to choose the map language and place-name script for the project or the current sheet.
4. Choose **File → Save** to keep the project as a `.fantatlas` file. Use **File → Export Image…** to share an image of the map.

## Save and reopen projects

The editor generates maps and saves projects on your device. Use **Recent projects** to resume in the same browser. Keep a `.fantatlas` file for backups or to open the project on another device.

After the first visit finishes caching the app, you can use the same URL in the same browser or launch the installed web app while offline.

JavaScript delivered to browsers can be inspected. This distribution is not
an open-source release of Fantatlas.
