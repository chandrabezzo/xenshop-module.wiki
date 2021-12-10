```
|-- CHANGELOG.md
|-- LICENSE
|-- README.md
|-- analysis_options.yaml
|-- example_product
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
|   |   |       |   |           '-- product
|   |   |       |   |               '-- example
|   |   |       |   |                   '-- example_product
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
|   |   |-- i18n
|   |   |   |-- locales
|   |   |   |   |-- product_en.dart
|   |   |   |   '-- product_id.dart
|   |   |   '-- product_strings.dart
|   |   '-- product_endpoint.dart
|   |-- data
|   |   |-- datasources
|   |   |   |-- product_datasource.dart
|   |   |   '-- product_datasource_impl.dart
|   |   |-- mappers
|   |   |   |-- product_mapper.dart
|   |   |   '-- rating_mapper.dart
|   |   |-- models
|   |   |   |-- product_model.dart
|   |   |   '-- rating_model.dart
|   |   '-- repositories
|   |       '-- product_repository_impl.dart
|   |-- domain
|   |   |-- entities
|   |   |   |-- product.dart
|   |   |   '-- rating.dart
|   |   |-- repositories
|   |   |   '-- product_repository.dart
|   |   '-- usecases
|   |       |-- retrieve_categories.dart
|   |       '-- retrieve_products.dart
|   |-- presentation
|   |   |-- get
|   |   |   |-- product_binding.dart
|   |   |   '-- product_controller.dart
|   |   |-- pages
|   |   |   '-- base_products_page.dart
|   |   '-- widgets
|   |       |-- add_to_cart_widget.dart
|   |       |-- filter_product_widget.dart
|   |       '-- product_widget.dart
|   '-- xenshop_product.dart
|-- pubspec.yaml
'-- test
    '-- xenshop_product_test.dart
```