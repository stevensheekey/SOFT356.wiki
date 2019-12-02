# SOFT356 Model Loader Report

## Tools and Versions used
When it came to doing the model loader I used Visual Studio 2019 as this is the version I have been using for the past year so I am familiar with this version of the tool. And for the development of the OpenGL side I used OpenGL 4.0 as I felt like this would have all of the functionality I would need to get most of the work done.

## How to use the program
To use the program, I have made you simply start the program and then in the console window type in the file path of the object you’d like to load. For example, one file path would be “Media\creeper\creeper.obj” (without quotation marks) and this will begin the loading of the creeper .obj file with all of the textures.

Before the object is rendered you’ll need to enter in the model scale size for example the best size for the creeper model is a scale size of 2 and for the boat obj file the best scale size is 0.01. After entering the scale size, the model will begin to load and render and after a few seconds it will appear on the screen.

After loading the model, you can then rotate the model by using the W, A, S, D keys and this will rotate the model. You can also adjust the scale once it has loaded by using the X and Z keys. The Z key is used to increase the scale and then the X key is used to reduce the scale size. There is a limit on the zoom out function due to the fact that if the user zooms out too much the model becomes inverted so the limiter stops this from happening.

The final feature is once the model is loaded if you press the T key you'll be able to change the texture and the model will draw in polygon mode. Once this has been pressed you can re-apply the texture by pressing the R key and this will stop the model showing in polygon mode and will draw the full textures.

After you are done with the program you can press the Q key and this will terminate the program and after that the OpenGL window will close. Then just press any key on the keyboard to close the console window.

## How to navigate the through the code
The way the code works is relatively simple in areas. When the user begins the program the main loop is the first function to be called and this initiates all of the necessary functions that are required by OpenGL to make it work. After the initiation phase then another function is called which is userInput this is in charge of collecting the user input and then storing it for the objLoader class/function. After the user input has been stored then the rest of the important features of OpenGL are initialised/declared such as the shaders.

After all of that the next major function is called and that is the loadOBJ function that is used to process the data from obj files and put them into a format that is suitable for OpenGL to understand. This is done by passing a number of vectors into the function so that they can be returned to the main function once they have been processed and filled up with the correct data. Within the loadOBJ function there are a few complex operations going on such as string splitting to make sure that the correct data is getting stored and not just junk that is not needed. After the splitting of the strings there is then an operation that goes on where the vertices data is then organised based on the values of the faces in the obj file. After the vertices data has been organised it is then placed into the vector that will be sent back to the main function and there is no need to modify the vector or data inside of it as it is already in the correct format and order by this point. All that needs to be done now is to render the data stored inside of that vector.

The next step is to push the data from the vectors into buffers that will store the data ready for OpenGL to draw it as OpenGL only draws data from these buffers. So the vertices data gets passed into one buffer and the UV data gets passed into another separate buffer and they are then both drawn at the same time by the same drawArrays() function. And to draw a second model in the scene the same approach is used just with different buffers with different IDs and different data being passed into it.

For the loader that pretty much sums up how it all works. However, a few side notes being that the loader can only load .obj files and cannot process any other types of file but can successfully load all of the test obj files. And there are multiple models that can be loaded i.e. the creeper and the boat can be loaded into the same scene. But the scale is off so you’ll have to zoom in/out to see both the models in turn but they are both in the same scene.

