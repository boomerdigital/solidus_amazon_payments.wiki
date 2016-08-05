* [About Amazon Login and Pay](#about-amazon-login-and-pay)
* [Installing the Extension](#installing-the-extension)
* [Registering Your Site](#registering-your-site)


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

![image](https://cloud.githubusercontent.com/assets/6445334/17443569/4e940c7e-5b09-11e6-994b-8b182657bd8e.png)

From there, follow these steps:
1. Click the Get Started! button to start the process.
2. On the Welcome screen enter your Legal Name, click the User Agreement checkbox, and then click the Continue button.

![image](https://cloud.githubusercontent.com/assets/6445334/17443583/60b489ce-5b09-11e6-8394-950051c11bff.png)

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
  a. Make sure ‘Login with Amazon’ is selected from the pull-down at the top of the page.
  b. At the bottom of the **Application Information** section, click the Edit button.
  c. Next to **Logo Image**, click the **Choose File** button and select a 150px by 150px PNG image of your logo.
  d. Click the **Save** button to save your changes.
8. Next, you’ll need to flesh out your store details:
  a. Select one of the ‘Amazon Payments Advanced’ options from the pull-down at the top of the page. (Doesn’t matter which.)
  b. From the **Settings** menu in the upper-right corner, select **Account Info**.
  c. Fill out the **Seller Information** section, which is used for customer-facing emails.
  d. In the **Legal Entity** section, you’ll need to supply your tax identity information. (Click the **Launch Interview Wizard** link, if you haven’t supplied this information already.)
  e. In the **Deposit Method** section, click the **Add** button to the right to add your bank account you your seller account.
9. Once you’ve filled everything out, head back to the Magento admin page to configure the extension.