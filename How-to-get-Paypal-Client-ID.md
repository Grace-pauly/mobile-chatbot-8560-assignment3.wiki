
Paypal is one of the most popular and safest payment gateway interface used by millions of users across the globe. From business accounts to individual accounts there are a huge number of PayPal users everywhere.

Are you thinking about using PayPal as one of the social login options on your site?

You have come to the right place. This article aims to educate the readers about how to use PayPal as a social login option. To use PayPal social login, you need to install a social login module on your store. You can check out the modules available for PrestaShop, OpenCart, and Magento here.  After installing the module, you need the following PayPal API details to configure the social login.

Paypal Client ID
Paypal client secret

The steps to obtain PayPal API, Client ID and Client Secret are discussed below

Steps to get Paypal API, Client ID and Client Secret
Step 1: First of all, visit Paypal Developer Network, and on the screen that appears, Login to the dashboard.

<img width="493" alt="image" src="https://user-images.githubusercontent.com/90855274/159782651-54534631-966d-48a8-97f3-7cc05a5553ee.png">

After successful log-in, you will be able to access the dashboard. Click on Create App button.

<img width="511" alt="image" src="https://user-images.githubusercontent.com/90855274/159782859-56b20147-c776-48f0-b304-8a8fce4e85c3.png">

Step 2: Here is “Application details”, enter the name of your Application and click Create App Button.

<img width="496" alt="image" src="https://user-images.githubusercontent.com/90855274/159782921-6106a6bc-b325-472c-85a3-b20703ef7aed.png">

Step 3: Make needful changes and save the settings. You will get the Client ID, Sandbox account details, and Secret Key on the next page.

<img width="514" alt="image" src="https://user-images.githubusercontent.com/90855274/159782942-5f9fdc0b-db53-4cb1-a519-1d2d736b84f8.png">

Step 4: Set App return URL (live) as plugin redirect page URL of your store. In case you are using our Social login module (PrestaShop, OpenCart, or Magento) with SEO Friendly URL for your store, then use this for redirect URL –

http://www.yourstore.com/module/socialloginizer/paypal

Otherwise, use this –

http://www.yourstore.com/index.php?fc=module&module=socialloginizer&controller=paypal

On this page itself, you will get the Client Id and Client Secret in LIVE API CREDENTIALS section. However, you cannot use them until you complete step 5.

<img width="315" alt="image" src="https://user-images.githubusercontent.com/90855274/159783232-9d52f359-0563-4bf0-baec-3303ecc849f5.png">

Step 5: Make sure that the live APIs are selected in LIVE APP SETTINGS tab completely as shown below:

<img width="323" alt="image" src="https://user-images.githubusercontent.com/90855274/159783299-198eb515-21fe-4a75-9a0a-4d1398a93948.png">

Step 6: Now when you have correctly selected the live APIs, you can use the client secret and client ID to let your customers log in to your store using their PayPal account.

Just copy and paste these API details in specified fields of your social login module and save the configuration. You are ready to accept PayPal social login on your store. In case you are using our Social Loginizer module (PrestaShop, OpenCart, or Magento) then the interface to enter the PayPal API details will look something like this.

<img width="608" alt="image" src="https://user-images.githubusercontent.com/90855274/159783344-12466d4e-a07c-45a5-b5dd-f27560aee2fd.png">



Reference :https://www.knowband.com/blog/user-manual/get-paypal-api-client-id-client-secret/