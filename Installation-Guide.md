<h1 align="center">
    INSTALLATION GUIDE
</h1>

---

## Table of Contents

1. [Requirements](#requirements)
2. [Manual Installation](#manual-installation)
3. [Download Prebuilt](#download-prebuilt)

---

## Requirements

> System demands will be increased as later versions roll out, check back for changes.

1. 2-core processor. (_Single core process may work but will experience hiccups_)
2. 256MB of RAM.
3. JRE 17 or higher. [[**DOWNLOAD HERE**]](https://jdk.java.net/)
4. Windows, Linux, MacOS.

## Manual Installation

> This section will walk you through how to download & compile the code.<br>
> This project is operated using Maven. Therefore, you need [**MAVEN**](https://maven.apache.org/download.cgi)
(version 3.8 or higher) to compile the source code.

1. Download an appropriate version that compatible with your machine from the link above.<br>
2. Follow the instruction from maven's readme.<br>
3. Clone this repo: <br>
   * Development branch: `git clone --depth 1 https://github.com/knighthat/InteractiveDeck-Desktop`
   * Release (latest): `git clone --depth 1 https://github.com/knighthat/InteractiveDeck-Desktop/tree/latest`
4. Go to source directory: `cd InteractiveDeck-Desktop`<br>
5. Compile source with: `mvn validate test package`
   * **_validate_** command is optional.
   * **_test_** command is optional (Source code is tested on branch [latest](../tree/latest), but untested
     on [development](../tree/development).
6. Compiled JAR file will be located inside **_target/_** folder.

## Download Prebuilt

> Project is still in **beta** version, it is marked **_release_** because it met certain requirements, not because it
> is stable.

Latest release can be found [**HERE**](https://github.com/knighthat/InteractiveDeck-Desktop/releases/latest).<br>

If you prefer truly latest version (bleeding edge/experimental features). <br>
Please follow [Manual Installation](#manual-installation) steps to compile code from [development](../tree/development)
branch.
