# How to test Drop Feeds with a different language than you default language ?
1. Download and install the targeted language pack from  [addons.mozilla.org](https://addons.mozilla.org/en-US/firefox/language-tools/)
2. Go on [about:config](about:config) page
3. Set "intl.regional_prefs.use_os_locales" to false
4. Set "intl.locale.requested" to the the targeted language code
5. Restart Firefox, now Firefox and Drop Feed work with the targeted language
6. To go back to your default language, go on about:config, then right click on "intl.regional_prefs.use_os_locales" then select "reset" and right click on " "intl.locale.requested" then select "reset", and restart Firefox.
