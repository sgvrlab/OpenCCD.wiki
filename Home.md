## Contents of the Distribution
The archive contains all the libraries (except for opengl and glut) and include files needed to build applications using OpenCCD. 
The following is a description of what each folder contains:

   1. **Src**: source code for the OpenCCD library
   2. **Doc**: documentation for the OpenCCD library
   3. **Demo1**: one example demonstrating usage of the OpenCCD library
   4. **include**: header files that should be included to an application

Basic APIs are explained in below. Please see the full CCD_API documentation for details. [ [Click Here](http://sglab.kaist.ac.kr/OpenCCD/Doc/index.html)  ]

***
## OpenCCD
### Create an Object

    obj1.beginObject( # of frames , # of vertices, # of triangles, object type ); 
        // set vertices' info. of each frame
        obj.setVtx(0, 0, Vec3f(0, 0, 0));
        ...
        // set triangles' info. of each frame
        obj.setTri(0, 0, 1, 2);
    obj.endObject();

### Set and Perform CCD

    CCD ccd;
    CCD_Output output;
    CCD_Object obj1, obj2;
    
    ccd.setOutput( &output );
    ...
    // Set Info. of objects
    ...
    obj1.setID( ccd.addObject( &obj1 ));
    obj2.setID( ccd.addObject( &obj2 ));

    ccd.readyCCD(0, 10, 0);
    
    while( ) {
        ccd.performCCD();
        // move to next frame or update model Info.
    }
