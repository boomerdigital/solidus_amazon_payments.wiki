* [About Amazon Login and Pay](#about-amazon-login-and-pay)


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