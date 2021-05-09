This document will detail how to test the app's translations in Chrome. It will cover how to efficiently test in a development environment as well as in production.


## Testing Translations in an Development Environment
1. To test your translations in a development environment, we recommend changing the `detectLanguage` function in `src/lib/i18next` to always return `"my"`. This is what `navigator.language` returns in Chrome if your default language is set to Burmese. After refreshing, text containing translations should be translated to Burmese.

![image](https://user-images.githubusercontent.com/35501399/117561727-3cdd3600-b04e-11eb-8208-03106f5dab5e.png)


## Testing Translations in a Production Environment
To test translations in a production environment, you'll need to temporarily set your browser language settings to Burmese. The following procedure will detail how to do this for Chrome.
1. Open your browser's settings page. You can do this by clicking the top right triple dot icon and hitting "Settings"
![image](https://user-images.githubusercontent.com/35501399/117561794-cbea4e00-b04e-11eb-85ea-8c4510057768.png)

2. When on the "Settings" page, search for "Language" and click the dropdown to expose a section labelled "Order languages based on your preference"
![image](https://user-images.githubusercontent.com/35501399/117561842-22f02300-b04f-11eb-9d36-86185950916d.png)

3. Press "Add Language" and select "Burmese" if it not already there. Then, put "Burmese" as the top choice so that it's the most preferred.
![image](https://user-images.githubusercontent.com/35501399/117561869-56cb4880-b04f-11eb-829e-64d83f3a4790.png)

4. (Optional) Open an incognito window and navigate to `https://meepanyar.netlify.app` and make sure that the app is translated
![image](https://user-images.githubusercontent.com/35501399/117561891-87ab7d80-b04f-11eb-800e-0dfc23263da9.png)

5. Once finished testing, make sure to move "English" (or whatever language was originally your most preferred) back to its original spot.