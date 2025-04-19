# SwiftUI Core Location Tutorial

## Overview
This project is focused on using CoreLocation, Google Places API, and FireBase.
Adding CoreLocation features to your IOS apps is a pretty seamless process. Let's run you through the process.

## Getting Started
- You will need Xcode 16 or higher.
- You will also need to create a FireBase account if you would like to store your data, you can make it here https://firebase.google.com.
- Lastly, we will be using Google Places API (new) and their nearby search feature https://developers.google.com/maps/documentation/places/ios-sdk/nearby-search.


## Steps

1. ### Adding permissions

Once you've created your empty project in Xcode you will need to go to Settings -> info. Press the + next to Bundle name, and insert Privacy - Location When In Use Usage Description. Once you've done that there will be a string value to the right that asks for the text that displays to the user when asking permission. This is basically telling the user why you need their permission, make sure this is convincing because if they say no you won't be able to get their location. 


<img width="927" alt="Screenshot 2025-04-18 at 8 20 29 PM" src="https://github.com/user-attachments/assets/2ed31fcf-da45-4377-bf66-6e0d89cc02a4" />

2. ### Creating an account in FireBase and Google Places API (new)

Firebase has a very in depth guide on how to get started with creating an account. https://firebase.google.com/docs/ios/setup

**We are using Firestore Database and Storage**

Google has good documentation for creating a Google Cloud project. https://developers.google.com/maps/documentation/places/ios-sdk/cloud-setup

**Once you have your account set up you will want to enable Places API (new)**

<img width="1440" alt="Screenshot 2025-04-18 at 8 43 06 PM" src="https://github.com/user-attachments/assets/81c84c95-259e-4bf7-bd57-681c0fac70a5" />

They will give you an API key which I will show you where to store later.

After creating your Firebase project, download the `GoogleService-Info.plist` file and add it to your project by dragging it into your Xcode project navigator.

### Setting up Firebase dependancies

Next, add the Firebase dependencies to your project using Swift Package Manager:
1. Go to File -> Add Packages...
2. Enter the Firebase iOS SDK URL: https://github.com/firebase/firebase-ios-sdk
3. Select the Firebase products you need: FirebaseFirestore and FirebaseStorage set the targets of those two for your app name.

### Setting up Google Places SDK dependencies

Add the Google Places SDK to your project using Swift Package Manager:
1. Go to File -> Add Packages...
2. Enter the Google Places SDK URL: https://github.com/googlemaps/google-maps-ios-utils
3. Select the GooglePlaces package

# Adding the code

## Managers. 
Here is where you create your location manager.

Create a file called LocationManager.swift

What the location manager does is bridge your app and the device's GSP/location services.

A useful tutorial I found to help (which my code is based on) https://www.andyibanez.com/posts/using-corelocation-with-swiftui/

```swift
import CoreLocation


class LocationManager: NSObject, ObservableObject, CLLocationManagerDelegate {
    // creates instance of CLLocationManager
    private var locationManager = CLLocationManager()
    
    // optional location property - this lets UI know when its value changes
    // can be nil so needs to be handled accordingly
    @Published var location: CLLocation?
    
    // initializer
    override init() {
        // calls super's initializer (NSObject)
        super.init()
        
        // dont understand tbh lol
        self.locationManager.delegate = self
        
        // Sets desired accuracy for location updates
        self.locationManager.desiredAccuracy = kCLLocationAccuracyBest
        
        // requests permission to use location services
        self.locationManager.requestWhenInUseAuthorization()
        
        // starts updating the users location
        self.locationManager.startUpdatingLocation()
    }
    
    // this gets called when the location manager gets an updated location
    func locationManager(_ manager: CLLocationManager, didUpdateLocations locations: [CLLocation]) {
        // unwraps last location
        guard let location = locations.last else { return }
        self.location = location
    }
    
    // called when authorization changes
    func locationManager(_ manager: CLLocationManager, didChangeAuthorization status: CLAuthorizationStatus) {
        switch status {
        case .notDetermined:
            self.locationManager.requestWhenInUseAuthorization()
        case .authorizedWhenInUse, .authorizedAlways:
            self.locationManager.startUpdatingLocation()
        case .restricted, .denied:
            // Handle restriction or denial
            break
        default:
            // catch all statement
            break
        }
    }
}
```


### In your app file, which will be called YOUR_PROJECT_NAMEApp.swift, 

Add this code, **Here is where you include your API key from google places**

What this does it initialize Google Places and Firebase.

```swift
import SwiftUI
import GooglePlaces
import Firebase
class AppDelegate: NSObject, UIApplicationDelegate {
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey : Any]? = nil) -> Bool {
        GMSPlacesClient.provideAPIKey("YOUR API KEY")
        FirebaseApp.configure()
        print("AppDelegate's didFinishLaunchingWithOptions is running")
        return true
    }

}
```

Make sure to add this below to actually call the initialization. **RoamApp is just my version, yours will be named differently**

```swift
@main
struct RoamApp: App {
    @UIApplicationDelegateAdaptor(AppDelegate.self) var appDelegate
    @StateObject private var locationManager = LocationManager()
    @StateObject private var locationViewModel = LocationViewModel()
    
    var body: some Scene {
        WindowGroup {
            ContentView()
                .environmentObject(locationManager)
                .environmentObject(locationViewModel)
        }
    }
}

```

# ViewModels

Next you will need to create a file called LocationViewModel.swift

What this does is create a list of locations, we call @MainActor because this will update the screen and needs to be on the main thread.

This code below references two other pieces of code which I will show and explain below. The code I am referring to is LocationData and the function addLocationItem.

```swift
import Foundation

@MainActor
class LocationViewModel: ObservableObject {
    @Published var locations: [LocationData] = []

    func addLocationItem(location: LocationData) {
        Task {
            await addLocation(location: location)
        }
    }
}
```

## Data files

The first file you need to create is LocationData.swift
What this file does is take in the data from the location manager (the name comes from google places api) and put it into a codable struct that can be accessed in a list which is the first piece of code I referenced just above this.

This is stored in Firebase Firestore
```swift
import Foundation
import GooglePlaces

struct LocationData: Identifiable, Codable {
    var id = UUID()
    var name: String?
    var latitude: Double
    var longitude: Double
    var date = Date()
    var imageUrl: String?
}
```

The second file you need to create is ImageData.swift

What this is used for is the returned photo metadata from the google places api. This is what is stored in firebase Storage
```swift
import Foundation

struct ImageData: Identifiable, Codable {
    var id = UUID()
    var locationId: UUID
    var url: String
    var filename: String
} 
```