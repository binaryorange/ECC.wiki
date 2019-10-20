# Welcome to the ECC - **Extended ClippedCamera** - wiki!
Here you will find all of the information you will need to fully utilize the functionality of this _**scene**_.

Yes, ECC is in fact a standard Godot scene, which means you can import it into any project and drop it in!

Of course, you will need to configure your project to have some new inputs, but that is small work compared to coding your own camera system completely from scratch!

# What is the point of ECC, and why is it better than Godot's default ClippedCamera node?
The point of ECC is to override and enhance Godot's own ClippedCamera node. It adds the following features:
* Occluding objects between the camera and player will not allow the camera to clip through until the camera is close enough, thus stopping the camera from "bouncing" back and forth if you're passing over a lot of geometry with breaks in it.
* Zooming support
* Smoother camera movement
* Customizable Gimbal setup with zoom markers, which you can move in the scene to indicate new zoom positions

# How Does ECC Work?
ECC works by taking the _**collision**_ information from the _**ClippedCamera**_ node, and feeding that data into the _**View Camera**_, which is just a standard camera node. The _**View Camera**_ is then positioned according to the collision data.

Attached to the _**View Camera**_ is an _**Area**_, which uses a sphere shape.  It is the _**CollisionProbe**_, and it alerts the camera to any collisions it detects, thus allowing the camera to clip only when it actually touches geometry - this is how I overrode the distancing behavior.  By default, _**ClippedCamera**_ will _**NOT**_ take distance into account, and will clip whether an occluding object is 1 unit away, or 100, which is not how most cameras work.

This is all set up in a simple Gimbal, which allows for camera rotations without complicated math.

To learn how to set up your project for ECC, please click here!

