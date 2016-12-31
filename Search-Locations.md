## Search Locations in App
This app implements a map search results in a table. Selecting a table row will cause a pin to drop on the map. The pin will have a callout button that app-switches to Apple Maps for driving directions.

Files:
- ViewController.swift
- LocationSearchTable.swift
- Main.storyboard

Steps:
- Configure the location permission prompt message
- Set up the Location Manager. CLLocationManager is the object you’ll use for pretty much anything location related. You will use it to prompt the user for permission, and ask the device for the current location. Delegate methods are used to handle any responses. The CLLocationManager variable gives you access to the location manager throughout the  scope of the controller.
- Set up the Location Manager Delegate. The Location Manager Delegate methods process Location Manager responses. 
- Set up a Map Kit View
    - Wire up auto-layout constraints. 
    - Wire up the map delegate. 
    - Enable the user’s location on the map
    - Create an IBOutlet. The IBOutlet is your handle to the Map Kit View object. 
- Search
    - Set up the Table View Controller. 
    - Embed the View Controller inside a Navigation Controller. 
    - Set up the UISearchController
- Search for locations using MKLocalSearchRequest. 
    - Wire up map elements
    - Set up the API call