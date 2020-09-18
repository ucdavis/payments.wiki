When you need to configure CyberSource to host a payment page, they call that payment configuration "Secure Acceptance".

## Create a profile

Login to https://ubctest.cybersource.com/ebc2/ (or live/prod alternative) and navigate to "Payment Configuration -> Secure Acceptance Settings".

Click "New Profile" in the upper-right, fill out the fields and choose "Hosted Checkout" and select "Payment Tokenization" before clicking submit.

## Set the profile options

You can now choose what type of cards to support under "Payment Settings", choose what information to show and require under "Payment Form", and make the form look nicer under the "Branding" tab.

## Response Pages and Merchant Callback

Under "Notifications", if you are using a merchant callback then check "Merchant POST URL" and fill in the url.

Under "Customer Response" you can setup hosted pages where CyberSource will return the user too once the payment is completed or cancelled.

## Security & Keys

You need to create a "Security Key", which will consist of an "AccessKey" and a "Secret" key and which is good for two years.  Under "Security" just click the "+" sign, give the key a name and leave the defaults and you will be presented with the keys.  Copy them somewhere safe.

In order to use the payment form you will need the "AccessKey" and "Secret" key as well as the "Profile ID".