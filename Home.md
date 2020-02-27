This section is just to detail my progress as I work on this.



commit 97e6db4e275833c4f647c97112754987a54c6f5c:

![](https://github.com/edrickhong/screens/blob/master/raytracer/trace000.png)

Initial work setting up a window and getting the aspect ratio right. Currently just casting a ray per pixel and coloring the hit points

commit 515f5634c050ff85503f4ecaeb487bd179ea524e on the dev branch:

![](https://github.com/edrickhong/screens/blob/master/raytracer/trace001.png)

Initial work to get light bounces. Not meant to be accurate at all but the shows look weird. Will debug this when I get the time. Also reduced the window size to 720x480 because of the time taken to compute the image

Uncommited as of today:
![](https://github.com/edrickhong/screens/blob/master/raytracer/trace002.png)

Seems to be better though the shadows that are meant to appear between the plane and the elevated sphere's aren't quite visible. Not sure what it is, but we will investigate once we have a better rand function
