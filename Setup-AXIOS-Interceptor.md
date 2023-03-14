### Axios interceptor

If we want to send autheticated requests to the shopify then we must have session token as a Bearer token in every request which refreshes every 2 seconds.
So we are making an instance of axios here which will have latest session token everytime we hit request.
We must use this instance instead of axios. ( We are modifying axios for session tokens )

Refer Refer [this](https://community.shopify.com/c/shopify-apis-and-sdks/getting-session-token-in-axios-intercept/td-p/1084650) shopify doc for more info. shopify doc for more info.

```javascript
import axios from "axios";
import { getSessionToken } from "@shopify/app-bridge-utils";
import { createApp } from "@shopify/app-bridge";

const instance = axios.create();

const shopifConfig = {
    apiKey: __SHOPIFY_API_KEY,
    host: new URLSearchParams(location.search).get('host'),
    forceRedirect: true
}

const app = createApp(shopifConfig);

instance.interceptors.request.use(function (config) {
    return getSessionToken(app) // requires a Shopify App Bridge instance
        .then((token) => {
            // Append your request headers with an authenticated token
            config.headers.Authorization = `Bearer ${token}`
            return config
        })
})

// Export your Axios instance to use within your app
export default instance;

``` 