The first of the two issues selected by the group was a [**feature request related to phone number formats**](https://github.com/Marak/faker.js/issues/727).

-----

## Context

The library lacks support for the generation of phone numbers in the international format, also known as the E.164 format.
 
As an example, the phone number 912 345 678 is only valid within Portugal. To call it from a different country, it must be typed in the E.164 format, +351 912 345 678, requiring the prefix for Portugal (+351).

Furthermore, the library isn’t capable of distinguishing local from international phone number formats. The generation of random phone numbers may output both types, and some locales may completely lack local or international formats.

The following code and output demonstrates that it’s not possible to directly obtain USA (en_US locale) phone numbers in the E.164 format at will.

![](https://i.imgur.com/fzRpqv9.png)

## Source code files

The file **lib/index.js** instantiates a locale-specific version of Faker and requires the Phone module. This instantiation is the module a user must interact with to use the library. 

![](https://i.imgur.com/2PXMYBL.png)

The Phone module, **lib/phone_number.js**, contains all the functions related to phone numbers, including the method used in the previous code snippet. 

![](https://i.imgur.com/hnsEsPN.png)

Finally, the phone number generator relies on a locale-specific enumeration of possible phone formats, located in the locales folder. For Portugal, this would be **lib/locales/pt_PT/phone_number/formats.js**.

![](https://i.imgur.com/WnHMw9m.png)

## Design of the fix

To ensure total compatibility with the existing features, we should not change the formats files. Instead, we should create another file for each locale (**local_international_formats.js**), which would include a local formats list and an international formats list. These new files would be imported by the index.js of each locale-specific phone formats module, and the main Phone module would have functions to use the local and international formats.

The proposed solution looks like this:

![](https://i.imgur.com/ohkkeLp.png)

As such, to implement this feature, it's necessary to modify these files once:
- lib/index.js (**Faker** in the UML above)
- lib/phone_number.js (**Phone** in the UML above)

For each locale, the following files must also be modified:
- lib/locales/**\<locale>**/phone_number/index.js (**PhoneNumberFormats** in the UML above)
- lib/locales/**\<locale>**/phone_number/local_international_formats.js (**LocalInternationalFormats** in the UML above. This file must be created)

## Fix source code

The new files contain objects with the properties “local” and “international”, each being an array. The following list is for the **pt_PT** locale (available at **lib/locales/pt_PT/phone_number/local_international_formats.js**).

![](https://i.imgur.com/iLIrYGp.png)

The locale-specific phone number formats module is now aware of the new lists (**lib/locales/pt_PT/phone_number/index.js**).

![](https://i.imgur.com/F1LN0TP.png)

The Phone module implements a few extra functions, which can be directly called by the user (**lib/phone_number.js**).

![](https://i.imgur.com/MoDMHCN.png)

Some other code changes were also necessary in order to fully implement this feature. 

[**The full list of changes can be found here.**](https://github.com/Marak/faker.js/compare/master...chffUA:phone)

We only implemented this feature for some locales (**en_GB**, **en_US**, **pt_PT**, **pt_BR** and **es**), as we believe that at this stage the implementation of the feature for each locale would be trivial (add one line of code to phone_number/index.js and a list of phone formats for that country) but very time-consuming (over 40 locales). This is also the reason why the pull request may fail automated testing.

This fix also solved [**another minor bug that was somewhat related to phone number generation**](https://github.com/Marak/faker.js/issues/675).

The next code snippet shows the end result of our fix, using the United States locale.

![](https://i.imgur.com/lKh6P9T.png)

## Pull request

[**Available here.**](https://github.com/Marak/faker.js/pull/763)
 
While the new feature works properly for the 5 locales we chose, automated testing doesn't like the fact that we didn't implement it for all supported locales.