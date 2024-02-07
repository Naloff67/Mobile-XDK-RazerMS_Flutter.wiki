## How to install !

1. first thing's first. Add `rms_mobile_xdk_flutter` dependency: In the `dependencies` section of your `pubspec.yaml` file, add `rms_mobile_xdk_flutter` as follows: 

```
dependencies:
  flutter: 
    sdk: flutter
  rms_mobile_xdk_flutter: ^version_number
```

#### Sample

![image](https://github.com/Naloff67/Mobile-XDK-RazerMS_Flutter/assets/89504625/871ba1fe-ec40-46c7-8e7c-580dbd4e1353)



Note: Replace `version_number` with the version of `rms_mobile_xdk_flutter`, it's recommended to use the latest stable version. 


2. Save `pubspec.yaml` file, After adding the dependency.

4. Open Terminal or command prompt, ensure that you are at the root directory of your project and run `flutter pub get`

```
flutter pub get
```

#### Sample 

![image](https://github.com/Naloff67/Mobile-XDK-RazerMS_Flutter/assets/89504625/d26352a2-acb7-4bb0-9a9f-a567041132d7)


Note :  This command fetches the dependencies listed in your `pubspec.yaml` file, including `rms_mobile_xdk_flutter`, and adds them to your project. 

5. Import and use `rms_mobile_xdk_flutter` : Now that You've added the package to your project, you can import and use it in your Flutter application code ! Import the package in the desired Dart file : 

```
import 'package:rms_mobile_xdk_flutter/rms_mobile_xdk_flutter.dart';

```

#### Sample
![image](https://github.com/Naloff67/Mobile-XDK-RazerMS_Flutter/assets/89504625/4eb1909b-f03a-4633-8e36-32e9d89f2f06)


That's it! You've successfully added the **rms_mobile_xdk_flutter** package to your Flutter project and can now leverage it's features within your application !
