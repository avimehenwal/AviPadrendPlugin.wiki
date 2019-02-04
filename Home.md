giving nodes a unique id
```
PADrend.getSceneManager().registerNode("root", rootNode);
```

shorthand to generate cube
```
var cube1 = new MinSG.GeometryNode(Rendering.MeshBuilder.createBox(new Geometry.Box(0,0,0,1,1,1)));

```
Displace the second cube
```
cube1.moveLocal(new Geometry.Vec3(-2, 0, 0));
```

Loading other modules/plugins inside your escript
```
static PM = Std.module('Waypoints/PathManagement');
static pathFile = __DIR__ + "/test.path";
```

[Camera Path](https://github.com/PADrend/Tutorials/blob/master/Tutorials/Developer_Guide/Experimental_Evaluation/Creating_Camera_Paths/CameraPath.escript)

WapointModule Function
```
.createpath(List scene node)
.activatepath

.createWaypointAtCam(0);
// or
PM.createWaypoint(transform, 3);
// transform=PADrend.getActiveCamera().getWorldTransformationSRT().translate/rotateLocal
// transform=new Geometry.SRT();
var srt = new Geometry.SRT();
path.createWaypoint(srt, 0);
srt.setTranslation(new Geometry.Vec3(0, 0, -50)); 
path.createWaypoint(srt, 1);

PM.showPath(true);
PM.animation_active(true);
PM.savePath(pathFile);
```

Moving camera at a position
```
PADrend.getActiveCamera().getWorldTransformationSRT().translateLocal(new Geometry.Vec3(0, 1 ,0));
PADrend.getActiveCamera().getWorldTransformationSRT().rotateLocal_deg(-90.0, new Geometry.Vec3(0,1,0));
```

[Create a GUI at script startup, with selectable lists](https://github.com/PADrend/Tutorials/blob/master/Tutorials/Developer_Guide/Graphical_User_Interface/Combining_GUI_Items_and_DataWrappers/GUIDataWrapper.escript)