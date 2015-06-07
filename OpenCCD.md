### Create an Object

    obj1.beginObject( # of frames , # of vertices, # of triangles, object type ); 
        // set vertices' info. of each frame
        obj.setVtx(0, 0, Vec3f(0, 0, 0));
        ...
        // set triangles' info. of each frame
        obj.setTri(0, 0, 1, 2);
    obj.endObject();

