![image](https://github.com/user-attachments/assets/f0378299-ff7c-45b6-910e-4823d669c4be)

Creating Navmeshes in this game is a bit more involved than in a normal game because of the need to have coverage on walls/ceilings due to the crawling enemies. Here's the current workflow I've made for it (subject to change):

![image](https://github.com/user-attachments/assets/b8e6e9dc-28ac-4156-a64f-bdb299d96b56)
1. Setup the scene with an 'ultimate parent' object (pictured as "[Environment]")
    * Under this 'ultimate parent' create two more parent objects, one for holding all the level/area stuff (pictured as "[Test Area]"), and another will be used solely for creating and holding the navmeshes (pictured as "[Navmesh Baking]")
        - The 'navmesh baking' object has a bit of a complicated heirarchy. It has a number of parent objects with different rotations. They're rotated so that their local +y points toward the various positive and negative axes. These objects all have a NavMeshSurface component attached. The surfaces will be created pointing at different directions. 
![image](https://github.com/user-attachments/assets/5fe099dc-d83e-4103-b476-912d5ce7603c)


