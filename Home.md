Welcome to the ImagePicker Andeoid Library documentation!

## Importing the library

1. In project-level gradle add new maven repository:

<pre>
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
</pre>

2. In app-level gradle add new implementation:

<pre>
dependencies {
    implementation 'com.github.ShiftHackZ:ImagePicker:v1.0'
}
</pre>

## Sample implementation

1. In order to receive images, implement ImagePickerCallback in your Fragment/Activity or as object:

<pre>
@Override
public void onImagesSelected(List files) {
    // Do whatever you want with list of files
    for (int i = 0; i < files.size(); i++) {
        // As example you can process each file inside for-cycle
    }        
}    
</pre>

2. Create an instance of ImagePicker using ImagePicker.Builder(), which require 2 mandatory params: current Activity and ImagePickerCallback:

<pre>
ImagePicker imagePicker = new ImagePicker.Builder(activity, callback)
    .useGallery(true)
    .useCamera(true)
    .useMultiSelection(true)
    .build();
</pre>

3. Launch the picker:

<pre>
imagePicker.start();
</pre>