shorthand to generate cube
```
var cube1 = new MinSG.GeometryNode(Rendering.MeshBuilder.createBox(new Geometry.Box(0,0,0,1,1,1)));
```

Displace the second cube
```cube2.moveLocal(new Geometry.Vec3(-2, 0, 0));```