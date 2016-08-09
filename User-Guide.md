* [About Amazon Login and Pay](#about-amazon-login-and-pay)
* [Installing the Extension](#installing-the-extension)
* [Registering Your Site](#registering-your-site)
* [Configuring the Extension](#configuring-login-with-amazon)
* [Configuring Amazon Payments](#configuring-amazon-payments)
* [Getting your Amazon keys from Seller Central](#getting-your-amazon-keys-from-seller-central)
* [Using Login and Pay for this Extension](#using-login-and-pay-for-this-extension)
  * [Overview of the buyer experience](#overview-of-the-buyer-experience)
  * [Login with Amazon](#login-with-amazon)
  * [Pay with Amazon](#pay-with-amazon)
 
## About Amazon Login and Pay
The extension adds two components to your Spree Commerce installation:
* a **Login** module that allows customers to seamlessly register and login using their Amazon account.
  * This functionality is provided by the spree_social extension and the payment extension,
when installed, will include the spree_social extension as a dependency.
* a **Payments** module that allows customers to complete checkout using the payment methods in
their Amazon account.

You’ll need to create an Amazon Login and Pay merchant account to use with the extension. This account is
where you’ll receive payments, see keys you’ll need to configure the extension, view reports, and configure
your deposit account.

More information about Amazon Login and Pay, including pricing, can be found at
[https://payments.amazon.com/merchant](https://payments.amazon.com/merchant). Registration takes just a few minutes, and In most cases, approval is instant.

Login and Pay for Spree Commerce follows standard order and payment flows for the Spree platform. For
more information see [https://guides.spreecommerce.com/user/](https://guides.spreecommerce.com/user/) on how to manage your orders and payment state in Spree commerce.

_Note: Amazon Login and Pay is not the same as Checkout by Amazon (CBA) or Amazon Flexible Payment Service (FPS). If you have accounts with either of these older services, you’ll still need to register for a new Login and Pay account to use this service._

## Installing the Extension
In order to install the extension, you’ll first need to ensure that you meet the following prerequisites:
* You’re using Spree Commerce version XXXXXXX
* SSL is installed on your site and active on your checkout and login pages.

Assuming the prerequisites are met, follow these steps to install the extension:

1. Add spree_amazon_payments to your Gemfile:
```code
gem 'spree_amazon_payments', github: 'amzn/spree_pay_with_amazon', branch: ‘23stable’
gem ‘spree_social’, github: ‘spreecontrib/spree_social’, branch: ‘23stable’
```

2. Bundle your dependencies and run the installation generator:
```code
bundle
bundle exec rails g spree_amazon_payments:install
bundle exec rails g spree_social:install
```

3. Be sure to answer ‘Y’ to any installation prompts about running db migrations.

## Registering Your Site
You will need to create an Amazon Payments account and register your site with this extension. There is a special [sign up link](https://sellercentral.amazon.com/hz/me/sp/signup?solutionProviderOptions=lwa%3Bmws-acc%3B&marketplaceId=AGWSWK15IEJJ7&solutionProviderToken=AAAAAQAAAAEAAAAQw%2B2XzpFj2GWN0gTo0twkdAAAAHAcjkEL%2FdK5mKZbaJyrLpiWRmzHCLnC5eLDc8TlCy4aHUaagtgrQcxbsBRi5Y3xsRv1jXEP2QFuCAniHYcBxE%2FpbFnuBaEBPHBANejgd8xYL4fBX8Fz3I9%2Fl5bmIYBWyvSCEP8MPJQ6KKCNwPGcV%2FDN&solutionProviderId=A31NP5KFHXSFV1) for associating your account to Spree Commerce

![image](https://cloud.githubusercontent.com/assets/6445334/17443771/7518f048-5b0a-11e6-85d2-a09ba114b837.png)

From there, follow these steps:
1. Click the Get Started! button to start the process.
2. On the Welcome screen enter your Legal Name, click the User Agreement checkbox, and then click the Continue button.

![image](https://cloud.githubusercontent.com/assets/6445334/17443786/94e57cf2-5b0a-11e6-8bb9-60a745be68a4.png)

3. On the next screen, there are several fields to fill out:
* **Application Name:** Enter the name of your website that you’d like displayed when a consumer logs in.
* **Application Description:** Enter a brief description of your site, if desired.
* **Privacy Notice URL:** Enter the URL of your site’s privacy policy, which will be displayed the first time a user logs in using Amazon on your site.
* **Allowed login domains:** Enter the secure domain of any domain names you’ll be operating your site on, including any testing or staging environments. Be sure to include any variations of the sub-domain, such as: https://yourstore.com/, https://www.yourstore.com/, https://store.yourstore.com/.
4. Click the **Submit** button.
5. The Summary of Amazon Payments Registration Information has all of the keys you need to connect the extension with your Amazon account—keep them handy.
_NOTE: You can always find these keys in your Amazon account dashboards, as well._
6. Click the **Continue to Seller Central** button to finish your registration and complete your store setup.
7. If you would like your store’s logo to appear on the Amazon Login screen:
  * Make sure ‘Login with Amazon’ is selected from the pull-down at the top of the page.
  * At the bottom of the **Application Information** section, click the Edit button.
  * Next to **Logo Image**, click the **Choose File** button and select a 150px by 150px PNG image of your logo.
  * Click the **Save** button to save your changes.
8. Next, you’ll need to flesh out your store details:
  * Select one of the ‘Amazon Payments Advanced’ options from the pull-down at the top of the page. (Doesn’t matter which.)
  * From the **Settings** menu in the upper-right corner, select **Account Info**.
  * Fill out the **Seller Information** section, which is used for customer-facing emails.
  * In the **Legal Entity** section, you’ll need to supply your tax identity information. (Click the **Launch Interview Wizard** link, if you haven’t supplied this information already.)
  * In the **Deposit Method** section, click the **Add** button to the right to add your bank account you your seller account.
9. Once you’ve filled everything out, head back to the Magento admin page to configure the extension.

## Configuring the Extension
Setting up Amazon Login & Pay allows your customers to login with their Amazon credentials and use any payment methods or contact information they have stored in their Amazon account. You can configure Login & Pay from the Spree administrative pages

Lets start by logging into you Spree admin

![image](https://cloud.githubusercontent.com/assets/6445334/17443835/d6671672-5b0a-11e6-844b-f031769673c3.png)

You can access your Amazon configuration through the Configuration tab in your Spree dashboard

Click **Configuration** to start

![image](https://cloud.githubusercontent.com/assets/6445334/17443860/f9b55e54-5b0a-11e6-9c25-7072610dcde6.png)

### Configuring Login with Amazon

Login with Amazon allows you to let Amazon users login to your site using their Amazon credentials. Lets start by adding Amazon as a Social Authentication Method

From the configuration screen, click **Social Authentication Methods** *
*this requires that you have installed the spree_social gem

![image](https://cloud.githubusercontent.com/assets/6445334/17443904/3095eec0-5b0b-11e6-94e6-1fc5f9876c83.png)

From the next screen, you will need to add a new authentication method, start by clicking the **New Authentication Method** button in the top right

![image](https://cloud.githubusercontent.com/assets/6445334/17443940/5773402e-5b0b-11e6-89c2-aa85937a716e.png)

The next screen lets you add an authentication provider, select **Amazon** from the drop down list

![image](https://cloud.githubusercontent.com/assets/6445334/17443948/6ce17f7a-5b0b-11e6-8a14-9f1d16b5f785.png)

On this screen you will need to add your keys for Login with Amazon that can be found in your seller central account at [seller.amazoncentral.com](https://sellercentral.amazon.com/gp/homepage.html). See instructions later in this guide for where to get the appropriate keys for these settings.

![image](https://cloud.githubusercontent.com/assets/6445334/17444002/b9795380-5b0b-11e6-87cc-047d385b5928.png)

Here you can enter your **API KEY** and **API SECRET**. These values correspond to your Login with Amazon **Client ID** and **Client Secret** in [Seller Central](https://sellercentral.amazon.com/gp/homepage.html)

![image](https://cloud.githubusercontent.com/assets/6445334/17490917/3a6b20fe-5d73-11e6-8619-8883eb27695b.png)

Enter your values for these keys, select the environment you wish to target with this added social authentication method and select whether it should be enabled immediately by setting **Active** to yes or no.
At this point, your site will allow users to login to your site using their Amazon account.

_What does this mean?_
Now, when buyers login to your site using their amazon account, an account will be created in the **Users** table in your Spree backend. This will tie orders to this user and capture their email address should you want to market to them at a later date

## Configuring Amazon Payments

To add Amazon as a payment method, you will need to add Amazon as a new payment method under **Payment Methods** in your Spree configuration and the appropriate keys.

### Adding a Payment Method

To begin, select **Payment Methods** from the right sidebar in your Spree administration page.
![image](https://cloud.githubusercontent.com/assets/6445334/17491140/55c56cdc-5d74-11e6-81b9-e944b1c9d6df.png)

Next, click the **New Payment Method** button in the top right. From the drop down list select **Spree::Gateway::Amazon**.
![image](https://cloud.githubusercontent.com/assets/6445334/17491179/8204626c-5d74-11e6-9301-1d508557afd3.png)

![image](https://cloud.githubusercontent.com/assets/6445334/17496252/69e29cc4-5d8a-11e6-9cb8-8fa6177703ba.png)

On this configuration page you will need to specify:
* **Name** - a common name for this payment method.
* **Description** - a description for this payment method
* **Environment** - the environment you are targeting
* **Display** - where you would like Amazon Payments to be used, available values are:
  * **Both** - show on front and back end (to buyers and administrators)
  * **Front End** - only show on the front end and disable any backend functionality. This option should not be used
  * **Back End** - do not show buyers the Pay with Amazon button on checkout, but provide the ability to manage captures and refunds on the back end. Useful for testing purposes or when protecting buyers from accidentally using Amazon Payments before you are ready
* **Auto Capture**
  * If set to yes, the funds will be captured at the time of purchase.
* **Active** - Disables the functionality completely.

When finished, click **Create** to save the new payment method. After creating initially Amazon client information fields will be available.

![image](https://cloud.githubusercontent.com/assets/6445334/17496820/f24067c0-5d8c-11e6-9186-df39934d7a23.png)

These are:
* Server
  * This should be either test or live depending on where you are running the plugin
* Test Mode
  * A flag for setting a sandbox mode in the Amazon Payments plugin that allows you to perform test orders without capturing real funds. You will need to create test buyer accounts associated with your Amazon Payments account in Seller Central. See this [video](https://www.youtube.com/watch?v=QvyKkKHBzUc) for more information on test buyer accounts.
* Client ID
  * The Login with Amazon client id. Amazon Payments requires this for authentication of buyers even if Amazon is not added as a social authentication method
* Merchant ID
  * Your Amazon Payments merchant/seller id. See later in this guide on how to register for a payments account and/or login to sellercentral.amazon.com to retrieve your keys
* AWS Access Key ID
  * Your Amazon Marketplace Webservices access key. This can be found at sellercentral.amazon.com.
* AWS Secret Access Key
  * The companion secret key also found at Seller Central. See later in this guide for more information.


## Getting your Amazon keys from Seller Central
_Amazon Client ID_
Lets start by getting your **AMAZON CLIENT ID**. Start by logging into your Seller Central account.

From your Seller Central dashboard, make sure that ‘Login with Amazon’ is selected from the pull-down at the top of the screen.

![image](https://cloud.githubusercontent.com/assets/6445334/17530687/a20746b0-5e46-11e6-90c3-a556a99958c8.png)

Under the **Web Settings** heading, you’ll find the **Client ID** and **Client Secret** (which you can reveal by clicking the **Show Secret** button).

Copy the Client ID to the AMAZON CLIENT ID field into your Amazon Payment Method.

_Amazon Merchant ID_
From your Seller Central dashboard, select either **Amazon Payments Advanced (Production View)** option from the top pull-down.

![image](https://cloud.githubusercontent.com/assets/6445334/17530765/f418a502-5e46-11e6-981e-2176869b6e27.png)

From the **Settings** menu in the upper-right, select **Integration Settings**.

![image](https://cloud.githubusercontent.com/assets/6445334/17530789/0ddc7400-5e47-11e6-995e-74aa5189b118.png)

At the top of the page, you’ll see Your **Merchant ID**

![image](https://cloud.githubusercontent.com/assets/6445334/17530812/2b1f2008-5e47-11e6-81bb-b8b929bf9035.png)

Copy the Merchant ID into your Amazon Payment Method for AMAZON MERCHANT ID

_Amazon MWS Access Key/Secret Key_

Your **AMAZON MWS ACCESS KEY** and **AMAZON MWS SECRET KEY** are available from the same **Amazon Payments Advanced (Production View)** drop down option.
From the top navigation bar of Seller Central, mouseover **Integration** on the left-hand side, and select **MWS Access Key** from the drop-down menu.

![image](https://cloud.githubusercontent.com/assets/6445334/17530872/6d9c239a-5e47-11e6-917d-06f7f34647cf.png)

On this page, you’ll see Your **Access Key ID** and Your **Secret Access Key** (again, click +Show to reveal it). 
Copy these values into your mazon Payment Method's fields for **MWS ACCESS KEY ID** and **MWS SECRET KEY** & save.

![image](https://cloud.githubusercontent.com/assets/6445334/17530912/9c707a7c-5e47-11e6-92af-e2f6c1cda68a.png)


Next log into Seller Central and select **Amazon Payments Advanced (Production View)** from the drop down.
From the **Settings** menu in the upper-right, select **Integration Settings**.

![image](https://cloud.githubusercontent.com/assets/6445334/17531018/1f56a0e2-5e48-11e6-8aad-28fa03f4d7d6.png)

In the _Instant Notification Settings_ section, click the **Edit** button.

![image](https://cloud.githubusercontent.com/assets/6445334/17531042/39e11e38-5e48-11e6-8130-3eab72618dd1.png)

Paste the URL you copied into the **Merchant URL** field

![image](https://cloud.githubusercontent.com/assets/6445334/17531063/53d0c370-5e48-11e6-99c6-b8e8372c529e.png)

## Using Login and Pay for this Extension

### Overview of the buyer experience

Having Amazon’s Login and Pay for Spree Commerce on your site means that buyers who have an Amazon
account can login to your site as registered users and/or pay with their Amazon account. Lets start by
showing you how Login with Amazon is shown to your buyers

### Login with Amazon

With Amazon added as a social authentication method buyers will see the following when logging in.
Specifically, the social authentication methods you have enabled will be shown under Sign in through one of
these services

![image](https://cloud.githubusercontent.com/assets/6445334/17531296/41f18864-5e49-11e6-97e7-4e4329f5b1c1.png)


When a customer clicks the Amazon logo, they will be redirected to an Amazon sign in page where they will enter their Amazon credentials for their normal amazon.com account.

![image](https://cloud.githubusercontent.com/assets/6445334/17531319/548c60de-5e49-11e6-8d7d-152e618809ea.png)

After logging in, they will be returned to the front page of your site, as a registered and logged in user.

![image](https://cloud.githubusercontent.com/assets/6445334/17531333/66068a60-5e49-11e6-8ed4-915167a8981f.png)

In the backend, customer account are captured in the **Users** table. Buyers who login with Amazon have their email captured automatically regardless of if they complete a checkout.

![image](https://cloud.githubusercontent.com/assets/6445334/17531353/7ae081e8-5e49-11e6-9e17-08beb4d67f50.png)

### Paying with Amazon
When a buyer uses their Amazon account to purchase items on your Spree Commerce store, they will be able to quickly checkout using the addresses and payment methods already stored in their Amazon account. Lets see what that experience looks like.

After adding some items to the cart, when buyers view the cart they will see a button for **Pay with Amazon**. The button may say Sandbox in the bottom right corner if **Test Mode** is enabled.

![image](https://cloud.githubusercontent.com/assets/6445334/17531384/9708a6b6-5e49-11e6-8616-a72ea21b1c74.png)

After clicking the Pay with Amazon button, the buyer will be shown a pop-up where they can enter their credentials

![image](https://cloud.githubusercontent.com/assets/6445334/17531416/bf2a6a12-5e49-11e6-88ff-ba1085f354bf.png)

After logging in successfully, the buyer is taken to a screen to start the checkout where the Amazon Address Book widget and the Wallet widget are shown.

![image](https://cloud.githubusercontent.com/assets/6445334/17531431/d3726b3c-5e49-11e6-9c7e-a3f014663910.png)

These widgets contain all payment methods and shipping addresses used by the buyer. Next, they click the **Save and Continue** button

Next they confirm their shipping details

![image](https://cloud.githubusercontent.com/assets/6445334/17531451/e9ff8d26-5e49-11e6-94d4-d9dfbc4dfd0c.png)

Clicking **Save and Continue** again, where they are taken to the order summary page and can place the order. Notice the addresses from the Amazon widgets are displayed here.

![image](https://cloud.githubusercontent.com/assets/6445334/17531479/fff8dea2-5e49-11e6-9da7-08be9fc4cddd.png)
