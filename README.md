## ⛔ Important Note!
This project that's available on [GitHub](https://github.com/A7md70242602GH/AdvancedFox) is for improving the visibility, the main repository for downloading and using the policies.json and user.js files are available on [Codeberg](https://codeberg.org/iAhmed_7024-Group/AdvancedFox).

# AdvancedFox

![Icon](images/Icon.png)

## Overview
**AdvancedFox** is a project that's free and open source and it provides some policies.json and user.js files for blocking ads, trackers, resisting fingerprint and cookies, improving performance, disabling Mozilla telemetry, disabling sponsored content and disabling AI features.

## ⚔️ All policies.json and user.js types
Files/Levels | 📄 policies (Privacy & Security) | 📜 user.js (Privacy & Security)
-|-|-
**💪🏻 Strong** | ✅ _Sets SearXNG as the default search engine, and installs uBlock Origin and NoScript by default._ | ✅ _Blocks ads and trackers and resists fingerprinting by default._
**🛡️ Medium** | ✅ _Sets SearXNG as the default search engine, and installs uBlock Origin by default._ | ✅ _Blocks ads and trackers and resists fingerprinting by default._
**🗡️ Weak** | ✅ _Sets SearXNG as the default search engine by default._ | ✅ _Blocks ads and trackers by default._

### ⚙️ Other policies.json and user.js types
1. **Disable AI Features.**
2. **Disable Mozilla Telemetry.**
3. **Disable Sponsored Content.**
4. **Performance.**
5. **Resisting Cookies**

## ✨ Features
- [x] **_Blocking ads by default._**
- [x] **_Blocking trackers by default._**
- [x] **_Resisting fingerprinting._**
- [x] **_Linux and Windows support._**
- [x] **_Free and open source project._**
- [x] **_Able to choose how much privacy protection you want._**
- [x] **_Better performance._**
- [x] **_Setting SearXNG (PrivAU) as the default search engine._**
- [x] **_Installing uBlock Origin by default._**
- [x] **_Disabling Mozilla telemetry._**
- [x] **_Disabling AI Features._**
- [x] **_Resisting Cookies._**
- [x] **_Disabling Sponsored Content._**

**After installing the policies.json (Privacy & Security) and user.js (Privacy & Security) files with strong level, this is the result in one of the best websites for testing web tracking (click [here](https://gitlab.com/iahmed_7024-group/advancedfox/-/blob/main/EFF-CYT_data.txt) to see detailed EFF data):**

![EFF Cover Your Tracks](images/EFF-CYT.png)

Note: You may not get this result, it's different between each device and each system.

## 🚫 Fingerprinting Problems In Firefox ESR 153

**There is one thing that may prevent your browser fingerprint from being non-unique**:

| Objects | Reasons |
|---------|---------|
| **Fonts** (Linux only) | _A structural restriction in Linux support for_ `font-visibility`_._ |

**Note:** You can fix fonts problem on Linux by restricting fonts for Firefox, to do this, follow this [wiki](https://gitlab.com/iahmed_7024-group/advancedfox/-/wikis/Restrict-Fonts).

## 📥 Installation

#### 📄 policies.json
1. Go to "[AFDC](https://gitlab.com/iahmed_7024-group/advancedfox/-/wikis/AFDC)".
2. In "Privacy & Security" section, choose the privacy level that you want to use.
3. Click on "policies.json" with the level that you chose.
4. Once it's downloaded, rename it to `policies.json` and then copy it.
5. Putting the file in the right position:

###### Linux:
**Official Build**: Go to the installation directory (it may be in `/opt/firefox/`), then go to `distribution` folder (create it if not available) and paste the file there.

**Package Manager**: Go to `/usr/lib/firefox/`, then go to `distribution` folder (create it if not available) and paste the file there.

**Commands** (you have to run it with privilege permissions):
1. `mkdir /opt/firefox-esr/distribution/ && mv <policies.json file location> /opt/firefox-esr/distribution/`.
2. `mkdir /usr/lib/firefox/distribution/ && mv <policies.json file location> /usr/lib/firefox/distribution/`.

###### Windows:
Go to `C:\Program Files\Mozilla Firefox\`, then go to `distribution` folder (create it if not available) and paste the file there.

6. Restart Firefox to apply changes.

#### 📜 user.js
1. Go to "[AFDC](https://gitlab.com/iahmed_7024-group/advancedfox/-/wikis/AFDC)".
2. In "Privacy & Security" section, choose your operating system.
3. Choose the privacy level that you want to use.
4. Click on the user.js file with the level that you chose.
5. Once it's downloaded, rename it to `user.js` and then copy it.
6. Open Firefox.
7. Type in the search bar: `about:profiles`.
8. Choose the profile that you want to add the user.js into it and then click on `Open Directory` in `Root Directory` section.
9. Backup your `prefs.js` file by copying and pasting it in the same location with `prefs.js.bkup` name.
10. Paste the user.js.
11. Restart Firefox to apply changes.

## 🛑 Deletion

#### 📄 policies.json
1. Remove the file:

###### Linux:
**Official Build**: Go to the installation directory (it may be in `/opt/firefox/`), then go to `distribution` folder and then remove the file.

**Package Manager**: Go to `/usr/lib/firefox/`, then go to `distribution` folder and then remove the file.

**Commands** (you have to run it with privilege permissions):
1. `rm /opt/firefox-esr/distribution/policies.json `.
2. `rm /usr/lib/firefox/distribution/policies.json `.

###### Windows:
Go to `C:\Program Files\Mozilla Firefox\`, then go to `distribution` folder and then remove the file.

2. Restart Firefox to apply changes.

#### 📜 user.js
1. Open Firefox.
2. Type in the search bar: `about:profiles`.
3. Choose the profile that you added the user.js into it and then click on `Open Directory` in `Root Directory` section.
4. Remove the `user.js` and `prefs.js` files.
5. Rename the `prefs.js.bkup` to `prefs.js`.
6. Restart Firefox to apply changes.

## 🪪 License
This project is licensed under [MIT License](https://mit-license.org/).

## ©️ Credits
- **A7** (or iAhmed_7024) ([GitLab](https://gitlab.com/iAhmed_7024) - [GitHub](https://github.com/A7md70242602GH))
- **SHIMORA** ([GitLab](https://gitlab.com/SHIMORA_6600X) - [GitHub](https://github.com/SHIMORA-6600X))

Project Version: **1.0.7**.