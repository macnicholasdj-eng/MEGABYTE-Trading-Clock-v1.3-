MEGABYTE TRADING CLOCK v1.3 — WINDOWS BUILD PACKAGE

WHAT THE UPLOADED v1.2 SOURCE CONTAINS
- A responsive HTML trading dashboard
- Web-app manifest and service worker for installable/offline browser use
- Zimbabwe time and broker time display
- Sydney, Tokyo, London and New York session model
- XAUUSD reference windows
- Session opening and closing bells using browser audio
- Browser notification/reminder logic

WINDOWS VERSION
This package wraps the existing v1.2 dashboard in an Electron desktop shell.
It is configured to produce a 64-bit Windows installer (.exe) through GitHub Actions.
The .exe has NOT been compiled in this package; GitHub's Windows runner performs that build.

BUILD USING GITHUB
1. Create/open a repository under your GitHub account.
2. Upload the CONTENTS of the MEGABYTE_Trading_Clock folder (not the outer ZIP folder).
3. Commit the files to the repository's main branch.
4. Open the repository's Actions tab.
5. Select "Build Windows EXE" and click "Run workflow".
6. When it succeeds, open the completed workflow run and download the artifact:
   MEGABYTE-Trading-Clock-Windows-v1.3
7. Extract the downloaded artifact. Run the .exe installer on Windows.

LOCAL BUILD (Windows with Node.js 20+)
  npm install
  npm run dist
The installer will be in dist/.

IMPORTANT LIMITATIONS
- This is a Windows desktop wrapper around the supplied web app, not a rewrite of its session calculations.
- The supplied v1.2 README says alerts are most reliable while the app is open; browser/platform background restrictions can prevent alerts when fully closed. The Windows desktop wrapper does not yet guarantee alarms while Windows is asleep or the app is closed.
- Broker time remains a fixed UTC offset, as documented in the supplied v1.2 README.
- Verify your broker's UTC offset before relying on broker-time display.
