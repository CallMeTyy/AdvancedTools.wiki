## Logging

In the unity project I have a script that takes care of the testing, which is called Log.  It has exposed parameters that can be used to tweak the tests and allow for the starting & stopping of tests. 

Within the inspector a file name for the log can be set, how long it will run, the shader material with the tessellation, the margin for FPS, the mode booleans for which run to use and how many runs it should do before it should stop.

Next to this you can also set it to automatically increase tessellation & thus automatically test the next values. For this you can set the amount to increase with and where to stop.

![Inspector](https://i.ibb.co/dJWZsxd/image.png)

Within the code I'm first getting data from playerprefs & checking which tessellation it is working with. It then creates a file with the set name and some data like which mode it is running & the date. It then starts a coroutine for the runtime, and starts logging the FPS in a List. After the time is ended it stores all data in the created log file and adds an entry to the multilog. 

There's some additional functions for the Start & Stop run button. It uses the ``Editor.isPlaying`` boolean to automatically switch the editor on and off, and within ``OnDestroy`` it checks if it should do another run and starts the editor if needed.

![CodeImg1](https://i.ibb.co/SrmJcr4/image.png)
  
![CodeImg2](https://i.ibb.co/5MDDZqf/image.png) 

![CodeImg3](https://i.ibb.co/nr1ZGRC/image.png) 

## Triangle Counter

One of the hardest challenges from this entire assignment was creating a counter for how many triangles are created for each subdivision. This required a lot of research, testing, manual counting and plain writing things out to find out how it actually works. After some time and a good night sleep I managed to find out how it works:

Tessellation happens in levels, upon reaching an uneven number (1,3,5,etc.) it subdivides the meshes. One triangle gets subdivided into the following amounts for the following tessellation levels:
- Tessellation 1: 1 triangle
- Tessellation 3: 13 triangles
- Tessellation 5: 37 triangles
- Tessellation 7: 73 triangles
- Tessellation 9: 121 triangles
- Tessellation 11: 181 triangles

For each level it keeps one center triangle, meaning that they increase with an even number each time.  
After putting the numbers together in a table in notepad, I started looking for patterns. I started by looking how much gets added each time, and finally moved over to seeing if there's a pattern between common divisions.

![CounterImg1](https://i.ibb.co/jgbh884/image.png)

This led me to seeing a pattern in each of the divisions. I first noticed it in 3, thus subdividing the amount that gets added (triangles-1) by 3.

![CounterImg2](https://i.ibb.co/zQNtWWx/image.png)

From there I started making predictions

``252 + 1 - 13	= 63 * 4	= 84 * 3	= 126 * 2`` 

Which after counting turned out to be true. So from there I could draw a line between the amount of triangles that are created and the tessellation level. 

This led me to creating the following recursive method:


![CodeImg4](https://i.ibb.co/r7SQMwt/image.png)

Due to time constraints this was not unit tested within Unity, but instead with the notepad & counting research I had already done.

## Mesh Builder

The mesh builder is a simple script that creates a plane based on a given amount of triangles. Of course, most triangle counts will not correspond to a perfect plane. In this case the plane will have holes. This was done to create a fair environment. It only visually impacts the mesh.

Within the editor you can specify whether you should generate the mesh using a triangle count you can set, or from the tessellation shader.
The log uses this script and always calls the "Generate Mesh From Tessellation" function, which calls the same as the function below but instead takes the tessellation and passes it through the TriangleCounter to get the amount of triangles wanted.

![image](https://user-images.githubusercontent.com/80900388/177045494-d00e4f21-a033-4055-a57b-6d3148cfee99.png)

**Code:**

![CodeImg5](https://i.ibb.co/QKqTyJ1/image.png)  
![CodeImg6](https://i.ibb.co/SB7rKb1/image.png)

## Shader

The code for the shader is relatively simple and is mostly based on the example for Tessellation from Unity. I added some simple vertex offset to simulate waves and added some parameters for controlling them. Furthermore I also changed color based on the sin wave so, even when tessellation is low, I can see where waves are supposed to be.

![image](https://user-images.githubusercontent.com/80900388/177138572-3c16e08e-ab59-4caa-a632-fa29203a06fa.png)  
![image](https://user-images.githubusercontent.com/80900388/177138654-5e492304-cbda-4a4c-8e3f-5c523b0d6bf5.png)


