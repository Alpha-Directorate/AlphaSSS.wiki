### Contents
* [**User Interface**](#user-interface)
* [**Security and Privacy**](#security-and-privacy)
* [**Internationalization and Localization**](#internationalization-and-localization)
* [**Plugins and Other Extensions**](#plugins-and-other-extensions)  
  
---

## User Interface

* <a name="G1"></a>`G1` <sup>`implemented:` [ASSS-199](https://alphasss.atlassian.net/browse/ASSS-199)</sup> 
**Responsive Web Design (RWD).**  
The User Interface (UI) shall be responsive and follow the fundamental RWD precepts. Because we use the [BuddyBoss]( http://www.buddyboss.com/product/buddyboss-theme/) theme, we will assume that it satisfies RWD principles as advertised. In addition, we will also assume that the following 2 plugins which we use: [BuddyBoss Media](http://www.buddyboss.com/product/buddyboss-media/) and [BuddyBoss Wall](http://www.buddyboss.com/product/buddyboss-wall/) likewise satisfy the rules of RWD. However, it is important to test and verify that *any* UI customizations added to BuddyBoss and related plugins do not break the responsiveness or functionality of the UI. Note that this global requirement cannot be completed as a single task; it must be retested continually as new UI elements are added, removed or otherwise modified from the original.

## Security and Privacy

* <a name="G2"></a>`G2` <sup>`implemented:` [ASSS-200](https://alphasss.atlassian.net/browse/ASSS-200), [ASSS-201](https://alphasss.atlassian.net/browse/ASSS-201)</sup> 
**Cryptographic Protection of Data Transfer.**  
AlphaSSS shall use the latest stable release TLS (Transport Layer Security) encryption technology together with HTTPS (Hypertext Transfer Protocol Secure) for *all* network communication exchanges: client-server as well as peer-to-peer.

* <a name="G3"></a>`G3` <sup>`planned:` [ASSS-219](https://alphasss.atlassian.net/browse/ASSS-219), [ASSS-220](https://alphasss.atlassian.net/browse/ASSS-220)</sup> **One-way Encryption of IP Address.**  
We shall treat IP address as private and sensitive personal information. Therefore, we shall *never* store on our server an unencrypted IP address of any user who interacts with our system via the Internet. The encryption shall be unique for each physical device end-point, but it shall be one-way only. In other words, decryption shall be impossible. AlphaSSS servers shall automatically purge from or encrypt the IP addresses in the web *server logs*. The *database* shall store only one-way unique encryptions of the IP addresses of our pre-member and members. (TODO: let's discuss this requirement prior to implementation.)

## Internationalization and Localization

* <a name="G4"></a>`G4`  <sup>`implemented:` [ASSS-221](https://alphasss.atlassian.net/browse/ASSS-221), [ASSS-222](https://alphasss.atlassian.net/browse/ASSS-222)</sup> **i18n and l10n Enabled.**  
All the visible text on the AlphaSSS WordPress website must be ready for translating and localizing. The internationalization shall follow the principles outlined in the WP codex, such as http://codex.wordpress.org/I18n_for_WordPress_Developers. Any plugins that do not support i18n out-of-the-box shall be modified or extended in such a way that any strings that are visible to website users can be appropriately internationalized and localized.

## Plugins and Other Extensions
*TODO: need to list here all the plugins or other extensions/services that we use. Also, need to clean up and remove plugins that we choose* not *to use. In fact, it might be a good idea to list all the plugins and their purpose on a separate page. Note credits for the plugins, where the credits are deserved!*
