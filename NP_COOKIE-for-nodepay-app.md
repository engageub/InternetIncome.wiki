1. Login to [Nodepay](https://app.nodepay.ai/dashboard).
2. Open Developer Tools and go to Application(Chrome) / Storage(Firefox).
3. Go to Local Storage > https://app.nodepay.ai and copy the value of np_webapp_token OR np_token (The big array of random numbers and letters). Token lifetime is 7 days.
4. Use this NP_COOKIE in `properties.conf` file.