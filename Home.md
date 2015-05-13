### Basic usage

The typical workflow for using Pulsewaves is the following.

1. Pulsewaves or Pulsewavestools object is initialised. Pulsewaves is the mostly the reader/writer object that manipulates pls and wvs files. Pulsewavestools inherits all the functionalities of Pulsewaves but also offers some tools to further manipulates the data.
2. Pulsewaves object reads all the information contained in the header as well as in the VLR and AVLR (f any).
3. a pulsewaves::readPulses() call is perform to get some data into memory. At that point, further processing can be done to the data.

Note that the use of Pulsewavestools is exactly the same as Pulsewaves. The only difference is the fact that Pulsewaves is a bare reader/writer, whereas Pulsewavestools also offers tools to filter and process some data.

##### Initialization of the object

```idl
plsObj=plusewaves(INPUTFILE="/path/to/plsfile")
plsObj=plusewavestools(INPUTFILE="/path/to/plsfile")
```

###### Available keywords

* INPUTFILE: is the fully qualified path the the Pulsewaves PLS file.

* NO_HEADER: if set, the header will not be output on the console.

* NO_VLR: if set, the VLR will not be output on the console.

* NO_AVLR: if set, the AVLR will not be output on the console.

* NO_GUI: if set, no graphical interface will be use.

* LOGMODE set how much verbose Pulsewaves is. By default it will output everything to the console. It can be turn off or directed to a file. The available keywords are; QUIET|FILE. If FILE is setup then an additional LOG = '\path\to\file.log' needs to be provided. If no LOG keyword is provided, then a file named 'idl_console_output.log' will be created in the user directory.

##### Loading data into Pulsewaves

```idl
Result = pls.readPulses( [BOUNDINGBOX=BBOX] [,/MIN] [,/MAX] [,POINTNUMBER=INDEX] [,/ALL])
```

Result will be a structure or an array of structure (other cases). The structure will correspond to the point format define by the Pulse format define in the header.

###### Available keywords

* BOUNDINGBOX : in, optional, type=dblarr(6)
     Geographical limit to filter the data. It can be Easting and/or Northing and/or Elevation values.
     The array need to be of one of the following format:

       [xMax, xMin, yMax, yMin, zMax, zMin] or, [xMax, xMin, yMax, yMin]

       [xMax, xMin], /XBOUND or [yMax, yMin], /YBOUND or [zMax, zMin], /ZBOUND

       [zMax], /MAX, or [zMin], /MIN
       
* INDEX : in, optional, type=long

     INDEX can be either one point index (long) and range of continuous points [pointMinIndex, pointMaxIndex], or a collection of discrete points lonarr(n).

* XBOUND, YBOUND or ZBOUND: in, optional, type=boolean

     Set the axe to use (X,Y or Z) for the filtering

* MAX : in, optional, type=boolean
     Set the boundingBox value as the maximum (cutoff) elevation value. This is a required Keyword if the boundingBox has only one value.

* MIN : in, optional, type=boolean
     Set the boundingBox value as the minimum (cutoff) elevation value. This is a required Keyword if the boundingBox has only one value.

* ALL : in, optional, type=boolean
     If present, will return all the points of the PLS file.

* NO_SAVE : in, optional, type=boolean
     if set, the pulseBlock is not store in the object data member, but it's return to the caller.


##### Some examples
***

To get all the points of the LAS file. Result is an array of structure (of LAS point)
```idl
Result = lasobj.getData(/ALL)
```

To get the 250th data point
```idl
pointData = lasobj.getData(pointNumber = 250)
```

To get the associated waveform, i.e. the 250th waveform (if the LAS version support waveforms)
```idl
wavefromData = lasobj.getWave()
```

To get a set of data points - 100th to 199th point - it could also be any index array with non-consecutive indexes.
```idl
index = indgen(100)+100
pointsData = lasobj.getData(pointNumber = index)
```

To get data that lie into the bounding box define by the 4 elements array
```idl
pointsData = lasobj.getData(boundingBox=[486492.218750D, 486419.937500D, 239796.812500D, 239399.734375D])
```

To get data that are above 10 m and below 25 m
```idl
pointsData = lasobj.getData(boundingBox=[25.D, 10.D])
```

To remove all the points below elevation 0 m
```idl
pointsData = lasobj.getData(boundingBox=0., /MIN)
```

***