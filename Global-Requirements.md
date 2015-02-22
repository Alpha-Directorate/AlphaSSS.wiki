# Global Functional and System Requirements

## User Interface

* **<a name="G1"></a>`G1` Responsive Web Design (RWD).**  
The User Interface (UI) shall be responsive and follow the fundamental RWD precepts. Because we use the [BuddyBoss]( http://www.buddyboss.com/product/buddyboss-theme/) theme, we may assume that it satisfies RWD principles as advertised. In addition, we may also assume that the following 2 plugins which we use: [BuddyBoss Media](http://www.buddyboss.com/product/buddyboss-media/) and [BuddyBoss Wall](http://www.buddyboss.com/product/buddyboss-wall/) also satisfy the RWD commandments. However, it is very important that *any and all* UI customizations added to BuddyBoss and related plugins do not break the responsiveness of the site. We must ensure that the UI adapts gracefully to *any and all* screen sizes.

## Security

* **<a name="G2"></a>`G2` Cryptographic Protection of Data Transfer.**  
AlphaSSS shall use the latest available TLS (Transport Layer Security) encryption technology together with HTTPS (Hypertext Transfer Protocol Secure) for *all* network communication exchanges: client-server as well as peer-to-peer.
