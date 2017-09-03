# Docker

The Docker image is being stored at the Docker Hub [`tecnospeed/pastor`](https://hub.docker.com/r/tecnospeed/pastor/).

It's based on **CentOS 7** ([`centos:7`](https://hub.docker.com/_/centos/)) and uses the **Node.js 8** (following the [official instructions](https://nodejs.org/en/download/package-manager/#enterprise-linux-and-fedora)).

The **Chromium** is installed by the [puppeteer](https://github.com/GoogleChrome/puppeteer) `install.js` script during the `npm install`.

The following packages are **dependencies** to run properly the Chromium on CentOS 7:
* GConf2
* gtk3
* libX11
* libXScrnSaver
* redhat-lsb

There are quite a few font-packages installed too:
* xorg-x11-utils
* xorg-x11-fonts-misc
* xorg-x11-fonts-75dpi
* xorg-x11-fonts-100dpi
* xorg-x11-fonts-Type1
* xorg-x11-fonts-cyrillic
* adobe-source-code-pro-fonts
* dejavu-sans-fonts
* ipa-gothic-fonts
* libreoffice-opensymbol-fonts

Look at the section "[Fonts](Fonts)" for a complete list of available fonts.