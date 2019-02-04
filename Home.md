giving nodes a unique id
```
PADrend.getSceneManager().registerNode("root", rootNode);
```

shorthand to generate cube
```
var cube1 = new MinSG.GeometryNode(Rendering.MeshBuilder.createBox(new Geometry.Box(0,0,0,1,1,1)));
// set colour
var meshBuilder = new Rendering.MeshBuilder();
meshBuilder.color(color);
color = new Util.Color4f(1, 0, 0, 1)
```
Displace the second cube mesh object
```
cube1.moveLocal(new Geometry.Vec3(-2, 0, 0));
// OR difference?
var node = new MinSG.GeometryNode(mesh);
node.setRelPosition(new Geometry.Vec3(x, y, 0));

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

Execute xpath like queries on node tree

Rendering Textures
```
// create input and output textures
var input = Rendering.createNoiseTexture(256, 256, false, 0.01);
var output = Rendering.createStdTexture(256, 256, true);

this.fbo := new Rendering.FBO();
this.mirrorTexture := Rendering.createStdTexture(renderingContext.getWindowWidth(), 
```

MinSG States
```
//create three polygone mode states with different modes
var fillState = new MinSG.PolygonModeState();
fillState.setMode(Rendering.PolygonModeParameters.FILL); // POINT and LINE
//add the states to the nodes
node1.addState(fillState);

//different culling states
//enable back face culling
var stateCullBack = new MinSG.CullFaceState();
stateCullBack.setCullMode(Rendering.CULL_BACK);

sceneNode += new MinSG.TransparencyRenderer();
var shaderState = new MinSG.ShaderState(shader);

	//create a material state and setting its properties
 	var materialState = new MinSG.MaterialState();
 	materialState.setAmbient(ambient);
 	materialState.setDiffuse(diffuse);
 	materialState.setSpecular(specular);
 	materialState.setShininess(shininess);
 	
 	//creating a new light node having a white light 
	var pointLightNode = new MinSG.LightNode(MinSG.LightNode.POINT);
	pointLightNode.setAmbientLightColor(new Util.Color4f(1.0, 1.0, 1.0, 1.0));
	pointLightNode.setSpecularLightColor(new Util.Color4f(1.0, 1.0, 1.0, 1.0));
	pointLightNode.setDiffuseLightColor(new Util.Color4f(1.0, 1.0, 1.0, 1.0));
	pointLightNode.moveLocal(new Geometry.Vec3(xMovement, 5, 5));
```

File Traversal
```
var fileContent = IO.loadTextFile(filePath);
if(IO.isFile(f)){
if(IO.isDir(f)){
```

Network Socket
```
//client
var socket = Util.Network.createUDPNetworkSocket(8080);
socket.open();
//server
static TCPServer = Util.Network.TCPServer;
static TCPConnection = Util.Network.TCPConnection;

```