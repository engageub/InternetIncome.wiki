1. Login to [Nodepay](https://app.nodepay.ai/dashboard).
2. Open Developer Tools and click on console.
3. Copy and paste the command `localStorage.getItem('np_token');` in the console and press Enter to get the cookie. (The big array of random numbers and letters). Token lifetime is 7 days.

![image](https://github.com/user-attachments/assets/4d49bec4-eb48-4ee6-a900-322ad2e206bd)

4. Use this value as NP_COOKIE in `properties.conf` file.