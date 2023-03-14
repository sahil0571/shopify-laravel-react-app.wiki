## Installation

Install this project via git

```bash
  git clone https://github.com/sp-artisan/laravel-react-app.git
  cd laravel-react-app
```

```bash
  composer Install
  npm Install
  php artisan key:generate
  php artisan migrate
  php artisan storage:link
```

### Development
Run below command to start development locally.
```bash
  npm run dev
```
Run below command to compile assets for the production.
```bash
  npm run build
```

    
## Environment Variables

To run this project, you will need to add the following environment variables to your .env file

First copy the .env.example file into .env file. Then update required things as per your configurations and Below variables are related to shopify.

If you have not cloned the repo then adding below variable in to .env file can do the work. 


**Requiered variables**

`SHOPIFY_API_KEY`  
`SHOPIFY_API_SECRET`  
`SHOPIFY_API_SCOPES`  
`VITE_SHOPIFY_API_KEY="${SHOPIFY_API_KEY}"` 

**These are optional variables**

`SHOPIFY_APP_NAME="${APP_NAME}"`  
`SHOPIFY_DEBUG=true` Make it false when you are in the production. 
`SHOPIFY_APPBRIDGE_ENABLED=true` True for embeded apps.  
`SHOPIFY_API_VERSION` Respected shopify API version which you are using. 


**Billing Variables**

`SHOPIFY_BILLING_ENABLED` true or false  
`SHOPIFY_BILLING_FREEMIUM_ENABLED` true or false  

