## 2.1.17460

- Fix security vulnerability (details to be published later, kudos to kta1kri for finding it and reporting it)


## 2.1.17343

- Fix crash on startup when using no_https option


## 2.1.17294

- Add built-in trusted certificate store
- Improve handling of web server TLS certificate
- Improve self-signed certificate security (now using P-384)
- Improve file manager compatibility with older browsers
- Enable IPv6 support by default
- Fix security vulnerability (details to come later)


## 2.1.15932

- Add import button for easier to VirtualHub for Web


## 2.1.15391

- Fix missing notifications with VirtualHub for web on http server that return chunk encoding data
- Fix USB support on Raspberry PI 1 that use Debian Trixie


## 2.1.14654

- Fix buffer overflow on a host with more than 8 network interfaces


## 2.1.14003

- Improve file manager
- Improve behaviour of log window with large logs


## 2.1.12672

- Improve behaviour of log windows
- Update Mbed TLS library (use v4.1)


## 2.1.12147

- Improve behaviour of log windows
- Improve power capture display
- Add Confirmation window when reverting settings from config window
- Fix private key regeneration
- Fix HTTPS certificate generation


## 2.1.11996

- Add Confirmation window when reverting settings from config window
- Improve power capture display


## 2.1.10684

- Fix dead lock in Home Assistant


## 2.1.10607

- Add --renew_cert option
- Prevent set of admin or user password containing @ and / character
- Fix problems with Yocto-3D interface
- Fix service installation on Linux
- Fix error when trying to get information about firmware for a non-standard device
- Fix SSDP discovery with IPv4
- Fix handling of command line options during service installation
- Fix parsing of deeply nested JSON structures
- Fix for CRC in UI file


## 2.1.9141

- First release