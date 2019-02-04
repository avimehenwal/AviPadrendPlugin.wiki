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

PM.showPath(true);
PM.animation_active(true);
PM.savePath(pathFile);
```


Moving camera at a position
```
PADrend.getActiveCamera().getWorldTransformationSRT().translateLocal(new Geometry.Vec3(0, 1 ,0));
PADrend.getActiveCamera().getWorldTransformationSRT().rotateLocal_deg(-90.0, new Geometry.Vec3(0,1,0));
```