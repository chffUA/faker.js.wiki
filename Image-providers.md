The second issue was also [**a feature request, related to random image providers**](https://github.com/Marak/faker.js/issues/755).

-----

## Context

The library can generate links to an image provider, based on a width, height and image category provided by the user (or default values, if none is provided). The websites themselves are responsible for the generation of random images – Faker only creates links to them. This works as demonstrated below.

![](https://i.imgur.com/7FFtBfm.png)

The module that contains the image generation functions is currently not working entirely as intended. Despite the library having two working image provider classes (**lib/image_providers/lorempixel.js** and **lib/image_providers/unsplash.js**), the Image module is hardcoded to work with Lorempixel, as seen below (line from **self.imageUrl( )** in **lib/image.js**).

![](https://i.imgur.com/LJQ6mmt.png)

As such, we found it convenient to fix this while tackling the core issue, which [**would also solve another issue**](https://github.com/Marak/faker.js/issues/679).

## Source code files

The file **lib/index.js** requires the Image module. From the point of view of the user, it works much in the same way as the Phone module.

![](https://i.imgur.com/TfIfkdP.png)

The Image module (**lib/image.js**) instantiates the image providers and contains all functions related to image generation. Most of those functions, like **abstract( )**, rely on **imageUrl( )**.

![](https://i.imgur.com/A6LCcdK.png)

![](https://i.imgur.com/UvtpDAP.png)

The image provider classes have their own functions and a main **imageUrl( )** method, but they’re not being used due to the hardcoding in the Image module.

## Design of the fix

A new class should be created for the third provider. The hardcoding should be removed and the Image module should rely on the provider’s functions.

To choose which provider to use, there should be some sort of provider selection function. Finally, the documentation of the Image module says that Unsplash is supposed to be the default provider, so that should be respected.

![](https://i.imgur.com/mq40iN1.png)

The proposed solution looks like this:

![](https://i.imgur.com/gYCEWQ2.png)

To implement the feature, these files must be modified:
- lib/image.js (**Image** in the UML above. **ImageProvider** must be created, not as its own class but as just a property of the **Image** object)
- lib/image_providers/lorempixel.js (**Lorempixel** in the UML above)
- lib/image_providers/unsplash.js (**Unsplash** in the UML above) 
- lib/image_providers/thispersondoesnotexist.js (**Thispersondoesnotexist** in the UML above. This file must be created)

## Fix source code

A new file for the third provider was created, with a structure very similar to that of the other two (**lib/image_providers/thispersondoesnotexist.js**). Each provider is responsible for generating URLs and handling options such as whether the connection should be http or https.

![](https://i.imgur.com/DFV64d4.png)

The Image module instantiates all three image providers and sets Unsplash as the default provider.

![](https://i.imgur.com/XcOMN1q.png)

A different provider can be chosen at any point during runtime.

![](https://i.imgur.com/4iUv0Iq.png)

The **imageUrl( )** function in the Image module now uses the active provider’s implementation of it.

![](https://i.imgur.com/OzoGmSZ.png)

Some more code changes were made for completeness and consistency. 

[**The full list of changes can be found here.**](https://github.com/Marak/faker.js/compare/master...chffUA:image)

With our fix, the Image module is now usable in the following way.

![](https://i.imgur.com/FhALvLH.png)

## Pull request

[**Available here.**](https://github.com/Marak/faker.js/pull/764)