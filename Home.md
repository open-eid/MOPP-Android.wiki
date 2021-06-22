Android application that allows signing containers with Mobile-ID, Smart-ID and ID-card 
and encrypting/decrypting containers with ID-card.

## Application

Application is developed using single-activity approach using 
[Conductor](https://github.com/bluelinelabs/Conductor) as navigator.

Architecture is based on MVI (Model-View-Intent) paradigm and relies heavily on 
[RxJava](https://github.com/ReactiveX/RxJava).

Code is organized in packages by feature:

* **crypto**
  * **create** - Encrypt/decrypt
  * **home** - Crypto tab in home view
* **eid** - My eID tab in home view
* **main**
  * **about** - Info screen in main menu
  * **diagnostics** - Diagnostics screen in main menu
  * **home** - Home screen
  * **settings** - Settings screen in main menu
* **signature**
  * **create** - Handles opening signature container files
  * **home** - Signature tab in home view
  * **list** - Recent documents tab in main menu
  * **update** - View/sign container documents

***

### Developing
The application uses [[FLAG_SECURE|https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE]] flag, to prevent window content to be shown on screenshots and video recordings. When developing the software, please use the FLAG_SECURE when creating new screens. More info about FLAG_SECURE window leaks is [[here|https://commonsware.com/blog/2016/06/06/psa-flag-secure-window-leaks.html]]

## Modules

Several modules are being developed along with the mobile application that can be used separately.

[[https://github.com/open-eid/MOPP-Android/blob/master/docs/images/mopp-overview.png|Relationships between application, modules and libraries]]

- [[Managing containers|Managing-containers-(sign‐lib)]]
- [[Crypto actions|Crypto-actions-(crypto‐lib)]]
- [[Working with card readers|Working-with-card-readers-(smart‐card‐reader‐lib)]]
- [[id-card-lib|id‐card‐lib]]
- [[configuration-lib|configuration-lib]]
- [[mobile-id-lib|mobile‐id‐lib]]
- [[smart-id-lib|smart‐id‐lib]]
- [[common-lib|common‐lib]]