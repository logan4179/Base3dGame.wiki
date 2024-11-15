![image](https://github.com/user-attachments/assets/f0378299-ff7c-45b6-910e-4823d669c4be)

Creating Navmeshes in this game is a bit more involved than in a normal game because of the need to have coverage on walls/ceilings due to the crawling enemies. Here's the current workflow I've made for it (subject to change):

![image](https://github.com/user-attachments/assets/c3cfa931-5273-44f0-b0c4-ecbe4285372e)
1. Setup the scene with an 'ultimate parent' object (pictured as "[Environment]")
    - Under this 'ultimate parent' create two more parent objects, one for holding all the level/area stuff (pictured as "[Test Area]"), and another will be used solely for 