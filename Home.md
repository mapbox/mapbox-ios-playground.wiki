### February 19, 2016

Today trying to dive deeper into Swift! Implementing [great circle calculation](https://github.com/mapbox/mapbox-gl-native/issues/1726).

* Structs in Swift can have methods, unlike structs in C++
* Ranges are weird: I want to use them as values and their usage in for loops makes them _look_ like values, but I don't think they actually are.

### February 18, 2016

**1:51PM** Things are going really well today: struggled for a while getting Alamofire and SwiftCSV to play nice, but today:

* Loaded a CSV file from S3 with Alamofire
* Parsed it as CSV with SwiftCSV
* Filtered it by startsWith [ref](https://www.weheartswift.com/higher-order-functions-map-filter-reduce-and-more/)

![Imgur](http://i.imgur.com/vLK3I0a.gif)

First app complete! It's like [zipdecode](http://benfry.com/zipdecode/) but with extent.

### February 17, 2016

Created [artboards for a running app](https://github.com/mapbox/mapbox-ios-playground/blob/master/mocks/artboards.pdf) and a zip code chooser app: this involved learning a bit of [Sketch 3](https://www.sketchapp.com/), which was fun but my version of the app has a [crippling bug](http://sketchtalk.io/discussion/1671/undo-woes) that keeps me from using undo/redo. Pretty tough.

But good news! Got a [first draft of the zipcode chooser](https://github.com/mapbox/mapbox-ios-playground/tree/master/VisualZipCode) - showing a map, with a text field, label, event listener, and auto layout working in concert. Making the layout adjust to the keyboard height was tricky - auto layout is smart, but in both cases where I was struggling for 'what to do' wrt connecting UI components to code, all I really needed was a ctrl-click to add an outlet, or drag an action to the code. So good news. The goal tomorrow is to implement the core of a [zipdecode](http://benfry.com/zipdecode/)-alike, which will involve writing some fun Swift!

### February 16, 2016

Morning was spent working on a presentation on Flow. Now working on understanding delegation and loading data.

### February 15, 2016

First full day of working on mobile. I'm reading [designcode.io](https://designcode.io/) as prep. Will have a minor distraction preparing a [talk for a meetup tomorrow about Flow](http://www.meetup.com/React-DC/events/228789414/).

Ideas:

* Animate map tilt to emphasize popups
* Tilt-shift effect combined with map tilt
* Blur effect combined with map pan/zoom animations

**11:57AM** read through the first chapter of designcode. It's a lot of design advice, most of which I've read before. Proceeded to start up the POI project again. Starting with a storyboard, a map as the whole view. Connected an outlet to the code by control-dragging from the interface builder to the view. This lets me access the map from code-land.

**12:44PM** getting a little lost reviewing documentation and seeing room for improvement. The docs are decent, though, powered by [Jazzy](https://github.com/realm/jazzy) which does JSDoc-ish generation.

**12:47PM** begin mission: add a button that tilts the map

**12:56PM** added the button, able print(). Dragged an action from the button's "Touch Up Inside" (ugh) outlet into the controller and used `print`.

**1:15PM** successfully implemented the ability to toggle map pitch!

```swift
    @IBAction func tiltButton(sender: AnyObject) {
        let newCamera = myMap.camera;
        if (newCamera.pitch == 60.0) {
            newCamera.pitch = 0.0;
        } else {
            newCamera.pitch = 60.0;
        }
        myMap.camera = newCamera;
    }
```

**1:53PM** Finished scrum: going to focus on adding an annotation to the map view

**2:25PM** Got the annotation working, returning to designcode. Bought Sketch Mirror.

**2:52PM** waiting on a volume license to sketch. Reading the Swift chapter of design code. Reading about Navigation Controllers, thinking about attacking the running map example first.

**4:01PM** Watched two screencasts from designcode about storyboards and segues. It suggests an aggressive use of the [Spring](https://github.com/mengto/spring) library to connect views by modal segues alone, which seems a bit like cheating. I think my app will need a navigation controller instead.