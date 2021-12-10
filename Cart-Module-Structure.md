```
|-- CHANGELOG.md
|-- LICENSE
|-- README.md
|-- analysis_options.yaml
|-- example_cart
|   |-- README.md
|   |-- analysis_options.yaml
|   |-- android
|   |   |-- app
|   |   |   |-- build.gradle
|   |   |   '-- src
|   |   |       |-- debug
|   |   |       |   '-- AndroidManifest.xml
|   |   |       |-- main
|   |   |       |   |-- AndroidManifest.xml
|   |   |       |   |-- kotlin
|   |   |       |   |   '-- co
|   |   |       |   |       '-- xenshop
|   |   |       |   |           '-- cart
|   |   |       |   |               '-- example
|   |   |       |   |                   '-- cart
|   |   |       |   |                       '-- MainActivity.kt
|   |   |       |   '-- res
|   |   |       |       |-- drawable
|   |   |       |       |   '-- launch_background.xml
|   |   |       |       |-- drawable-v21
|   |   |       |       |   '-- launch_background.xml
|   |   |       |       |-- mipmap-hdpi
|   |   |       |       |   '-- ic_launcher.png
|   |   |       |       |-- mipmap-mdpi
|   |   |       |       |   '-- ic_launcher.png
|   |   |       |       |-- mipmap-xhdpi
|   |   |       |       |   '-- ic_launcher.png
|   |   |       |       |-- mipmap-xxhdpi
|   |   |       |       |   '-- ic_launcher.png
|   |   |       |       |-- mipmap-xxxhdpi
|   |   |       |       |   '-- ic_launcher.png
|   |   |       |       |-- values
|   |   |       |       |   '-- styles.xml
|   |   |       |       '-- values-night
|   |   |       |           '-- styles.xml
|   |   |       '-- profile
|   |   |           '-- AndroidManifest.xml
|   |   |-- build.gradle
|   |   |-- gradle
|   |   |   '-- wrapper
|   |   |       '-- gradle-wrapper.properties
|   |   |-- gradle.properties
|   |   '-- settings.gradle
|   |-- ios
|   |   |-- Flutter
|   |   |   |-- AppFrameworkInfo.plist
|   |   |   |-- Debug.xcconfig
|   |   |   '-- Release.xcconfig
|   |   |-- Podfile
|   |   |-- Podfile.lock
|   |   |-- Runner
|   |   |   |-- AppDelegate.swift
|   |   |   |-- Assets.xcassets
|   |   |   |   |-- AppIcon.appiconset
|   |   |   |   |   |-- Contents.json
|   |   |   |   |   |-- Icon-App-1024x1024@1x.png
|   |   |   |   |   |-- Icon-App-20x20@1x.png
|   |   |   |   |   | (10 more...)
|   |   |   |   |   |-- Icon-App-76x76@1x.png
|   |   |   |   |   |-- Icon-App-76x76@2x.png
|   |   |   |   |   '-- Icon-App-83.5x83.5@2x.png
|   |   |   |   '-- LaunchImage.imageset
|   |   |   |       |-- Contents.json
|   |   |   |       |-- LaunchImage.png
|   |   |   |       |-- LaunchImage@2x.png
|   |   |   |       |-- LaunchImage@3x.png
|   |   |   |       '-- README.md
|   |   |   |-- Base.lproj
|   |   |   |   |-- LaunchScreen.storyboard
|   |   |   |   '-- Main.storyboard
|   |   |   |-- Info.plist
|   |   |   '-- Runner-Bridging-Header.h
|   |   |-- Runner.xcodeproj
|   |   |   |-- project.pbxproj
|   |   |   |-- project.xcworkspace
|   |   |   |   |-- contents.xcworkspacedata
|   |   |   |   '-- xcshareddata
|   |   |   |       |-- IDEWorkspaceChecks.plist
|   |   |   |       '-- WorkspaceSettings.xcsettings
|   |   |   '-- xcshareddata
|   |   |       '-- xcschemes
|   |   |           '-- Runner.xcscheme
|   |   '-- Runner.xcworkspace
|   |       |-- contents.xcworkspacedata
|   |       '-- xcshareddata
|   |           |-- IDEWorkspaceChecks.plist
|   |           '-- WorkspaceSettings.xcsettings
|   |-- lib
|   |   |-- app_pages.dart
|   |   |-- generated_plugin_registrant.dart
|   |   |-- main.dart
|   |   |-- main_page.dart
|   |   '-- translation_service.dart
|   |-- pubspec.yaml
|   |-- test
|   |   '-- widget_test.dart
|   '-- web
|       |-- favicon.png
|       |-- icons
|       |   |-- Icon-192.png
|       |   |-- Icon-512.png
|       |   |-- Icon-maskable-192.png
|       |   '-- Icon-maskable-512.png
|       |-- index.html
|       '-- manifest.json
|-- lib
|   |-- const
|   |   |-- cart_endpoint.dart
|   |   '-- i18n
|   |       |-- cart_strings.dart
|   |       '-- locales
|   |           |-- cart_en.dart
|   |           '-- cart_id.dart
|   |-- data
|   |   |-- datasources
|   |   |   |-- cart_datasource.dart
|   |   |   '-- cart_datasource_impl.dart
|   |   |-- mappers
|   |   |   |-- cart_mapper.dart
|   |   |   '-- cart_product_mapper.dart
|   |   |-- models
|   |   |   |-- cart_product_model.dart
|   |   |   |-- carts_model.dart
|   |   |   |-- product_model.dart
|   |   |   '-- rating_model.dart
|   |   '-- repositories
|   |       '-- cart_repository_impl.dart
|   |-- domain
|   |   |-- entities
|   |   |   |-- cart.dart
|   |   |   '-- cart_product.dart
|   |   |-- repositories
|   |   |   '-- cart_repository.dart
|   |   '-- usecases
|   |       |-- remove_cart.dart
|   |       '-- retrieve_carts.dart
|   |-- presentation
|   |   |-- get
|   |   |   |-- cart_binding.dart
|   |   |   '-- cart_controller.dart
|   |   |-- pages
|   |   |   '-- base_cart_page.dart
|   |   '-- widgets
|   |       '-- cart_widget.dart
|   '-- xenshop_cart.dart
|-- pubspec.yaml
'-- test
    '-- xenshop_cart_test.dart
```