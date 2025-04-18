# Number Drawer App Tutorial: Building a Machine Learning Digit Recognition Game with SwiftUI and CoreML

## Overview

This tutorial will guide you through creating "Number Drawer," an interactive SwiftUI app that challenges users to draw digits which are then recognized using machine learning. The app utilizes CoreML with a pre-trained MNIST classifier model to analyze hand-drawn digits and score the user based on how confidently the model says they've drawn the requested number.

In the Number Drawer app:
1. The user is given a target digit to draw (0-9)

![Blank app asking for using to draw the number 2](https://github.com/cgreco812/CIS357-Final/blob/main/images/2%20no%20drawing)

2. They can draw the digit on a grid using touch gestures

![Number 2 is drawn](https://github.com/cgreco812/CIS357-Final/blob/main/images/2%20with%20drawing)

3. The app uses a machine learning model to recognize the drawn digit
4. Users receive a score based on how confident the model is that they've drawn the correct digit

![Alert showing score is ](https://github.com/cgreco812/CIS357-Final/blob/main/images/Alert)

## Getting Started

### Requirements

To follow this tutorial, you'll need:

- **macOS**: Latest stable version
- **Xcode**: Version 16.3 or newer (may work with older version but not tested)

### Setting Up Your Environment

1. **Install Xcode**: Download and install the latest version of Xcode from the Mac App Store

2. **Create a New SwiftUI Project**:
   - Open Xcode
   - Choose "Create a new Xcode project"
   - Select "App" template
   - Set platform to "iOS"
   - Name your project "NumberDrawer"
   - Select "SwiftUI" for the interface and "Swift" for the language
   - Choose a location to save your project

3. **Download the MNIST CoreML Model**:
   - For this tutorial, we'll use a pre-trained MNIST classifier model
   - Download the model file from [Apple's Machine Learning page](https://developer.apple.com/machine-learning/models/) or create your own using [CreateML](https://developer.apple.com/machine-learning/create-ml/)

4. **Add the MNIST Model to Your Project**:
   - Drag the .mlmodel file into your Xcode project
   - Make sure "Copy items if needed" is checked

## Step-by-Step Coding Instructions

Let's build our app component by component. We'll start with the app structure, then build the home screen, drawing area, and finally integrate the CoreML model.

### 1. Setting Up the App Structure

First, let's set up the basic structure of our app: (This will be auto generated for you)

```swift
import SwiftUI

@main
struct CIS357_FinalApp: App {
    var body: some Scene {
        WindowGroup {
            HomeScreen()
        }
    }
}
```

### 2. Creating the Home Screen

The home screen provides a welcoming interface and entry point to our app. Create a new Swift file named `HomeScreen.swift` and add the following code:

```swift
import SwiftUI

struct HomeScreen: View {
    @State var showContentView = false
    
    var body: some View {
        ZStack {

            Color.blue.opacity(0.8)
            VStack(spacing: 35) {
                // Welcome title
                VStack {
                    Text("Welcome to")
                        .font(.title)
                        .fontWeight(.medium)
                        .foregroundColor(.black)
                    
                    Text("NUMBER DRAWER")
                        .font(.largeTitle)
                        .fontWeight(.bold)
                        .foregroundColor(.black)
                }
                //Play button to take you to main page
                Button(action: {
                    showContentView = true
                }) {
                    Image(systemName: "play.circle.fill")
                        .resizable()
                        .scaledToFit()
                        .frame(width: 80, height: 80)
                        .foregroundColor(.black)
                }
                
                Text("Tap to play")
                    .font(.headline)
                    .fontWeight(.bold)
                    .foregroundColor(Color.white)
                    .padding(.top)
            }
            
        }
        .ignoresSafeArea() //Ignore the safe area at the top of the screen
        .fullScreenCover(isPresented: $showContentView) {
            ContentView(showContentView: $showContentView)
        }
    }
}

#Preview {
    HomeScreen()
}
```

This code creates a simple welcome screen with a play button that transitions to the main game screen when tapped. The navigation works have having a full screen cover of our content view. The reseason we do this is because the traditional NavigationStack will interfer with the gesture recognized that we will go over later.

### 3. Building the Drawing Area

The drawing area is the heart of our app's user interface. It creates a grid where users can draw digits. Create a new Swift file named `DrawingArea.swift` and add:

```swift
import SwiftUI

struct DrawingArea: View {
    @Binding var erasing: Bool
    @Binding var pixels: [Double]
    
    @State var frames: [CGRect] = Array(repeating: CGRect(), count: 28 * 28)
    
    let columns = Array(repeating: GridItem(spacing: 0), count: 28)
    
    var swipeGesture: some Gesture {
        DragGesture(minimumDistance: 0, coordinateSpace: .global)
            .onChanged { value in
                if let match = self.frames.firstIndex(where: { $0.contains((value.location)) }) {
                    if erasing {
                        pixels[match] = 255 // (erasing) 255 = White in grayscale
                    } else {
                        pixels[match] = 0 // (drawing) 0 = Black in grayscale
                    }
                }
            }
    }
    
    var body: some View {
        LazyVGrid(columns: columns, spacing: 0) {
            ForEach(0..<pixels.count, id: \.self) { index in
                Rectangle()
                    .foregroundColor(Color(white: pixels[index]/255)) //White color is out of 1, so divide by 255 to convert
                    .overlay(
                        GeometryReader { geometry in
                            Color.clear
                                .onAppear {
                                    frames[index] = geometry.frame(in: .global)
                                }
                        }
                    )
            }
        }
        .gesture(swipeGesture) //Add the swipeGesture to the grid
        //Format the grid to improve visual appearance
        .aspectRatio(1, contentMode: .fit)
        .border(Color.black, width: 5)
        .cornerRadius(10)
        .frame(maxWidth: .infinity, alignment: .center)
    }
}
```

Let's break down how this drawing area works:

- We create a 28×28 grid (standard size for MNIST dataset) using SwiftUI's `LazyVGrid`
- Each cell is a `Rectangle` whose color is determined by the corresponding value in the `pixels` array which comes from the parent view
- We use `GeometryReader` to determine the frame of each cell in global coordinates
- A `DragGesture` lets users draw by changing the color of cells they touch
- The `erasing` binding determines whether dragging draws or erases

### 4. Creating the Main Content View

Now, let's starting building the main content view that contains our drawing interface and ML integration. First we'll start by setting up the view, then we'll dive into getting the CoreMl to work. Create a file named `ContentView.swift`:

```swift
import SwiftUI
import CoreML

struct ContentView: View {
    @State var erasing = false
    @State var pixels: [Double] = Array(repeating: 255, count: 28*28)
    @State var targetNumber: Int = 0
    @State var showingAlert = false
    @State var score: Double = 0.0

    @Binding var showContentView: Bool
    
    var body: some View {
        VStack {
            Text("Draw a perfect \(targetNumber)")
                .font(.subheadline)
                .fontWeight(.bold)
            
            DrawingArea(erasing: $erasing, pixels: $pixels)
            
            HStack {
                Button(action: {
                    erasing.toggle()
                }) {
                    if(erasing) {
                        Image(systemName: "eraser.fill")
                    } else {
                        Image(systemName: "eraser")
                    }
                }
                .padding(.leading, 0.0)
                
                Spacer()
                
                Button("Attempt") {
                    //This function will be added later on
                    _ = predictNumber(pixels: pixels) //Uses the model to predict the results
                    showingAlert = true
                }
                
                Spacer()
                
                Button(action: {
                    clear()
                }) {
                    Image(systemName: "trash")
                }
            }
            
            Spacer()
            
            Button(action: {
                showContentView = false
            }) {
                Image(systemName: "house.fill")
            }
        }
        .frame(maxHeight: .infinity, alignment: .top)
        .onAppear() {
            targetNumber = generateNumber()
        }
        .padding()
        .alert("You scored: \(score)%", isPresented: $showingAlert) {
            Button(action: {
                targetNumber = generateNumber()
                clear()
            }) {
                Text("OK")
            }
        }
    }
```

Let's examine the key components:

1. **State Variables**:
   - `pixels`: An array representing the 28×28 grid where users draw
   - `erasing`: Tracks whether the user is in drawing or erasing mode
   - `targetNumber`: The digit the user is asked to draw
   - `score`: Users score based on the percentage confidence of the model's prediction
   - `showingAlert` The boolean varaible which controls whether or not the alert will apear

2. **UI Elements**:
   - The drawing area to capture user input. Which is passed the `pixels` array and `erasing` variable
   - Buttons for erasing, submitting, clearing, and returning home
   - An alert to display the user's score. Which generates a new number for the user to guess and clears the drawing board

Now you may notice there are a couple of functions that are not defines. Let's define these then we can finally move onto working with the model. 

Here are the helper functions:
```Swift
private func clear() {
        for index in 0..<pixels.count {
            pixels[index] = 255
        }
    }

private func generateNumber() -> Int {
    return Int.random(in: 0..<10)
}
```
3. **Helper Functions**:
   - `clear()`: Resets the drawing grid by setting every pixel back to 255 (white)
   - `generateNumber()`: Uses Int.random to create a random target digit


Now we can begin working with the model. If you spent any time messing around with the MNIST model then you may have noticed that the model expects a `CVPixelBuffer` as an input for the image, so we will have to convert are `pixels` array into a `CVPixelBuffer`. This is a drawback of using the pretrained model from [Apple's Machine Learning page](https://developer.apple.com/machine-learning/models/) because if we created the model on our own we could've specified a different input.

Additionally, in order to get accurate results from our model the image must be in the same format of the data the model was trained on. For background, the MNIST model that we are using was trained on grayscale images size 28 x 28 with white numbers on black text. Luckily for use the images are already grayscale and 28 x 28, but we have black numbers on white text. So before we give the data to our model we need to invert the color to follow the format below.

![Number Drawer App Screenshot](https://github.com/cgreco812/CIS357-Final/blob/main/images/mnist_digit.png)

Let's create a function solves both of these problems. The functio will create our `CVPixelBuffer` and invert the color for our image. Call this function `createMNISTImage()`:


```Swift

private func createMNISTImage(from pixelArray: [Double], width: Int = 28, height: Int = 28) -> CVPixelBuffer? {
    // Create CVPixelBuffer
    var pixelBuffer: CVPixelBuffer?
    let status = CVPixelBufferCreate(
        kCFAllocatorDefault,
        width,
        height,
        kCVPixelFormatType_OneComponent8,  // 8-bit grayscale
        [kCVPixelBufferCGImageCompatibilityKey: true, kCVPixelBufferCGBitmapContextCompatibilityKey: true] as CFDictionary,
        &pixelBuffer
    )

    guard status == kCVReturnSuccess, let buffer = pixelBuffer else {
        print("Failed to create pixel buffer: \(status)")
        return nil
    }

    // Lock the buffer for writing
    CVPixelBufferLockBaseAddress(buffer, [])

    // Get a pointer to the pixel data
    guard let baseAddress = CVPixelBufferGetBaseAddress(buffer) else {
        CVPixelBufferUnlockBaseAddress(buffer, [])
        return nil
    }

    // Create a byte buffer from the pixel buffer
    let bytesPerRow = CVPixelBufferGetBytesPerRow(buffer)
    let bufferPtr = baseAddress.assumingMemoryBound(to: UInt8.self)

    // Fill the buffer with our drawing data
    for y in 0..<height {
        for x in 0..<width {
            let index = y * width + x
            // Convert 255 (white) to 0 and 0.0 (black) to 255
            var pix = pixelArray[index]
            if(pix == 0) {
                pix = 255
            } else {
                pix = 0
            }
            let pixelValue = UInt8(pix)
            bufferPtr[y * bytesPerRow + x] = pixelValue
        }
    }

    // Unlock the buffer
    CVPixelBufferUnlockBaseAddress(buffer, [])

    return buffer
    }
}
```

**Creating an Input Image**:
   The `createMNISTImage()` function converts our pixel array to a `CVPixelBuffer` format required by CoreML:
   - It creates a new pixel buffer with the right dimensions (28×28 by default)
   - It converts our drawing (stored as Double values in `pixels`) to the format expected by the MNIST model (white digits on black background)
   - It returns a properly formatted image buffer


Now that we have our `CVPixelBuffer` and it is formatted correctly, we can add the last step and have our model make a prediction on our image. This function will be called `predictNumber`

```Swift
private func predictNumber(pixels: [Double]) -> Int64 {
    guard let buffer = createMNISTImage(from: pixels) else {
        print("Failed to create image from drawing")
        return -1
    }

    let model = try? MNISTClassifier(configuration: .init())
    
    do {
        let prediction = try model?.prediction(image: buffer)
        
        if let classes = prediction?.labelProbabilities {
            let decimalScore = classes[Int64(targetNumber)]
            if(decimalScore != nil) {
                score = decimalScore! * 100
            }
        }
        
        guard let guess = prediction?.classLabel else {
            return -1
        }
        //This value will not be used but can be helpful if you add additional functionalities       
        return guess //Return what the model thinks the digit is
    } catch {
        print("error making predictions")
        return -1
    }
}
```

In this code we initialize our model, and pass it our formatted image buffer to predict on. Once the model is done predicting we can access the models confidence score for each digit in the `labelProbabilities` attribute which is a dictionary with Int64 as the keys (This may be named differently if working with a different model). Finally we get the number that the model believes we showed it, which is stored in the `classLabel` attribute. This value could also be retrieved manually be finding the digit with the highest confidence. 

# Further Discussion/Conclusions

Now that we have built the Number Drawer using a 28 x 28 grid of `CGRects` with a gesture recognized for the user to draw on, and pre-trained model to predict the image, lets explore alternative approaches.

### Alernative Model/Frameworks
For those who are not a fan of the pre-trained MNIST model used in this tutorial, a custom model could be trained using [CreateMl](https://developer.apple.com/machine-learning/create-ml/). Additionally, if you are not a fan of the CreateMl framework, you could create a model using [Tensorflow](https://www.tensorflow.org/) or [Pytorch](https://pytorch.org/). Both of these libraries have options to convert your model to a `CoreMl` model once you are done training it. Or alternatively there is [Pytourch Mobile](https://pytorch.org/mobile/ios/) which allow you to use your model on mobile devices without using `CoreMl`.

### Alternative Approaches for drawing

The 28x28 grid of `CGRects` was simple and worked well for this tutorial. However, there are several alternative ways to impalement this functionality:

1. **Using UIKit's Drawing Capabilities**:
   - `PencilKit` provides sophisticated drawing capabilities
   - `UIGraphicsImageRenderer` could be used to capture drawings at any resolution

2. **SwiftUI Canvas**:
   - Use SwiftUI's `Canvas` view for more direct drawing control
   - Implement custom paths and strokes for smoother lines
   - Create more sophisticated drawing tools with pressure sensitivity support
   - Allow for vector-based drawing that can be easily scaled

# See Also

The following tutorials have been very helpful while creating this app:

  - [SwiftUI Number Recognizer](https://www.youtube.com/watch?v=9OvzFjGtOYE&t=631s)
  - [Connecting SwiftUI to Core ML](https://www.youtube.com/watch?v=rUikf6LYiCs&t=642s)