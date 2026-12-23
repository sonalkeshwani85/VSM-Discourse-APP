VSM Motivational Discourse - phone app
======================================

THE APP HAS THREE TABS
 1. Home         - welcome, Dr. Kashyap, the monthly Zoom discourse
                   (Register to join), and the latest talks.
 2. Find Answer  - themes -> questions -> the best 3 talks for each.
 3. Discourses   - every discourse, with all its videos and shorts.

STEP 1. PUT IT ONLINE (free, GitHub Pages)
 a. Sign in at github.com. Click "+" > "New repository", name it
    vsm-discourse, choose Public, click "Create repository".
 b. Click "uploading an existing file". Unzip this folder and drag ALL the
    files inside it into the page. Click "Commit changes".
    (If you already have the older vsm-answers repository, you can upload
    these files there instead; they replace the old ones.)
 c. Settings > Pages > Branch: "main", folder "/ (root)" > Save.
 d. After a minute or two the app is at
       https://YOUR-GITHUB-NAME.github.io/vsm-discourse/

STEP 2. MAKE THE APK (Android app file)
 a. Go to pwabuilder.com, paste the address from step 1, click "Start".
 b. Click "Package for stores" > Android > "Generate Package".
    Keep the defaults. Download the zip.
 c. Inside it is an .apk file. Send it to an Android phone and tap it to
    install (the phone may ask you to allow installs from this source).
    The same zip has an .aab file: that is what you upload if you
    publish on the Google Play Store (one-time US$25 developer account).
 d. KEEP the "signing key" file from that zip safe. You need the same key
    for every future update of the app.

UPDATING LATER
 Send Claude your latest VSM_Find_Your_Answer_App file and ask for a new
 app folder. Upload the new files to the same GitHub repository. The APK
 picks up the changes by itself, because it shows the online version.
