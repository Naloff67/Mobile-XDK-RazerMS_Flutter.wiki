Welcome to the Mobile-XDK-RazerMS_Flutter wiki!



## How to install !

1. To start, add the `rms_mobile_xdk_flutter` dependency. In the `dependencies` section of your `pubspec.yaml` file, include `rms_mobile_xdk_flutter` as follows:


```
dependencies:
  flutter: 
    sdk: flutter
  rms_mobile_xdk_flutter: ^version_number
```

#### Sample
<img src ='https://github.com/Naloff67/Mobile-XDK-RazerMS_Flutter/assets/89504625/381ebce4-fa29-4891-83a1-bf1226a7c007'> 

Note: Replace `version_number` with the version of `rms_mobile_xdk_flutter`, it's recommended to use the latest stable version.

2. Save `pubspec.yaml` file, After adding the dependency.

3. Open Terminal or command prompt, ensure that you are at the root directory of your project and run `flutter pub get`

```
flutter pub get
```

#### Sample 
![image](https://github.com/Naloff67/Mobile-XDK-RazerMS_Flutter/assets/89504625/9c3ce607-aab8-43f1-a455-a5013d491eb3)

Note :  This command fetches the dependencies listed in your `pubspec.yaml` file, including `rms_mobile_xdk_flutter`, and adds them to your project. 

4. Import and use `rms_mobile_xdk_flutter` : Now that You've added the package to your project, you can import and use it in your Flutter application code ! Import the package in the desired Dart file : 

```
import 'package:rms_mobile_xdk_flutter/rms_mobile_xdk_flutter.dart';

```
#### Sample 

![image](https://github.com/Naloff67/Mobile-XDK-RazerMS_Flutter/assets/89504625/ab357c0a-6e52-4fc0-82bc-d04f990e1fea)

## Prepare the Payment Detail Object 

To Use `rms_mobile_xdk_flutter`, you will need the object outlined below. There are 2 types of fields. Mandatory you must fill in with the correct credentials. Optional fields

Note: Text within `< >` placeholders should be replaced with your own string.



```
var paymentDetails = {

    // Mandatory String. Values obtained from Razer Merchant Services.
    'mp_username' : '<username>',
    'mp_password' : '<password>',
    'mp_merchant_ID' : '<merchantid>',
    'mp_app_name' : '<appname>',
    'mp_verification_key' : '<vkey123>', 

    // Mandatory String. Payment values.
    'mp_amount' : '1.10', // Minimum 1.01
    'mp_order_ID' : '<orderid123>', 
    'mp_currency' : 'MYR',
    'mp_country' : 'MY',  
    
};
```

Below are the optional fields, depending on your business preference you may add to the  `var paymentDetails` object for you to use. 

```
// Optional, REQUIRED when use online Sandbox environment and account credentials.
    'mp_dev_mode': false,

// Optional String.
    'mp_channel' : '', // Use 'multi' for all available channels option. For individual channel seletion, please refer to https://github.com/RazerMS/rms-mobile-xdk-examples/blob/master/channel_list.tsv
    'mp_bill_description' : '',
    'mp_bill_name' : '',
    'mp_bill_email' : '',
    'mp_bill_mobile' : '',
    'mp_channel_editing' : false, // Option to allow channel selection.
    'mp_editing_enabled' : false, // Option to allow billing information editing.

    // Optional, for Escrow.
    'mp_is_escrow': '0', // Put "1" to enable escrow

    // Optional, for credit card BIN restrictions and campaigns.
    'mp_bin_lock' : ['414170', '414171'],   

    // Optional, for mp_bin_lock alert error.
    'mp_bin_lock_err_msg': 'Only UOB allowed',
    
    // WARNING! FOR TRANSACTION QUERY USE ONLY, DO NOT USE THIS ON PAYMENT PROCESS.
    // Optional, provide a valid cash channel transaction id here will display a payment instruction screen. Required if mp_request_type      is 'Receipt'.
    'mp_transaction_id': '',
    // Optional, use 'Receipt' for Cash channels, and 'Status' for transaction status query.
    'mp_request_type': '',

    // Optional, use this to customize the UI theme for the payment info screen, the original XDK custom.css file can be obtained at https://github.com/RazerMS/rms-mobile-xdk-examples/blob/master/custom.css.
    'mp_custom_css_url': '',

    // Optional, set the token id to nominate a preferred token as the default selection, set "new" to allow new card only.
    'mp_preferred_token': '',

    // Optional, credit card transaction type, set "AUTH" to authorize the transaction.
    'mp_tcctype': '',

    // Optional, required valid credit card channel, set true to process this transaction through the recurring api, please refer the Razer Merchant Services Recurring API pdf. 
    'mp_is_recurring': false,

    // Optional, show nominated channels.
    'mp_allowed_channels': ['credit', 'credit3'],

    // Optional, simulate offline payment, set boolean value to enable. 
    'mp_sandbox_mode': true,

    // Optional, required a valid mp_channel value, this will skip the payment info page and go direct to the payment screen.
    'mp_express_mode': true,

    // Optional, extended email format validation based on W3C standards.
    'mp_advanced_email_validation_enabled': true,

    // Optional, extended phone format validation based on Google i18n standards.
    'mp_advanced_phone_validation_enabled': true,

    // Optional, explicitly force disable user input.
    'mp_bill_name_edit_disabled': true,
    'mp_bill_email_edit_disabled': true,
    'mp_bill_mobile_edit_disabled': true,
    'mp_bill_description_edit_disabled': true,

    // Optional, EN, MS, VI, TH, FIL, MY, KM, ID, ZH.
    'mp_language': 'EN',

    // Optional, Cash channel payment request expiration duration in hour.
    'mp_cash_waittime': 48,
    
    // Optional, allow bypass of 3DS on some credit card channels.
    'mp_non_3DS': true,

    // Optional, disable card list option.
    'mp_card_list_disabled': true,

    // Optional for channels restriction, this option has less priority than mp_allowed_channels.
    'mp_disabled_channels': ['credit']  
```

For more descriptive explanation on each parameter fields, you can view the provided file below : 

[XDK parameters reference](https://github.com/Naloff67/Mobile-XDK-RazerMS_Flutter/files/14415257/XDK.parameters.reference.-.Sheet1.pdf)


## To start the payment module 
```
   String? result = await MobileXDK.start(paymentDetails);
   print("Result" + result!);
```

## XDK Built-in Checksum Validator Caveats

All XDKs come with a built-in checksum validator to validate all incoming checksums and return the validation result through the [mp_secured_verified] parameter. However, this mechanism will fail and always return false if merchants implement the private secret key (which is highly recommended and preferable). If you choose to implement the private secret key, you can ignore the [mp_secured_verified] parameter and send the checksum back to your server for validation.


### Private Secret Key checksum validation formula
```
chksum = MD5(mp_merchant_ID + results.msgType + results.txn_ID + results.amount + results.status_code + merchant_private_secret_key)
```


## Sample Result 

### Sample Transaction result in JSON String :
```
{"status_code":"11","amount":"1.01","chksum":"34a9ec11a5b79f31a15176ffbcac76cd","pInstruction":0,"msgType":"C6","paydate":1459240430,"order_id":"3q3rux7dj","err_desc":"","channel":"Credit","app_code":"439187","txn_ID":"6936766"}
```

### Parameter and meaning

- "status_code" - "00" for Success, "11" for Failed, "22" for *Pending.(*Pending status only applicable to cash channels only)
- "amount" - The transaction amount
- "paydate" - The transaction date
- "order_id" - The transaction order id
- "channel" - The transaction channel description
- "txn_ID" - The transaction id generated by Razer Merchant Services

Note: You can ignore any other parameters and values not stated above, and the results will still be displayed.

### Sample Transaction result in JSON String :

```
{"Error":"Communication Error"}
```

### Parameter and meaning:

- "Communication Error" - This error occurs when starting a payment process due to several possible reasons. Please contact Razer Merchant Services support if the error persists.

#### Possible Reasons :

1. Internet is inaccessible.
2. API authentication details (username, password, merchant identification, verification key).
3. Razer Merchant Services server is currently offline.

### The End 

That's all about it! You've successfully added the `rms_mobile_xdk_flutter` package to your Flutter project and can now utilize its features within your application!

Note: In case you feel confused or uncertain, you have the option to consult the sample project available in this GitHub repository to guide you.