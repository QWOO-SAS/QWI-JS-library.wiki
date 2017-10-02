# 1 <qwi-div> DOM object interface
\<qwi-div\> is the html tag to be used to insert a QWI instance in an HTML page. When an image, animation or slide-show, a \<canvas\> will be added to the DOM next to the \<qwi-div\>, unless you explicitly request not to or if you define one. When a document, an \<iframe\> inside the \<qwi-div\> is created.  
See below the different attributes you may set.  

|Name|Use|
|---|--------------|
|[src](#11-attribute--src)|Set the source|
|[canvas](#12-attribute--canvas)|Set a particular existing canvas as the rendering canvas|
|[ancestor](#13-attribute--ancestor)|Set an ancestor|
|[settings](#14-attribute--settings)|Set rendering parameters|
|[noautoload](#15-attribute--noautoload)|Avoid auto loading|
|[script](#16-attribute--script)|Set a script with some custom definitions|

In this chapter, we will see how to set theses attributes to exploit QWI capabilities.
## 1.1 Attribute : src
src has the exact same meaning as in \<img\> tag.  
Depending on your needs, there are many ways to set this attribute.
### 1.1.1 URL
The simplest and most intuitive way is to set src as an URL. The file will be downloaded, and displayed.
```HTML
<qwi-div src=”/images/mybeautifulimage.qwi”>
```
This will work whatever the QWI type.
### 1.1.2 Base64 / Base85Custom string
As with \<img\> tag, it is also possible to set src attribute to a Base64 or Base85Custom string. This is a suitable way to share a “self-decoding” QWI image as a html file, if QWI library is also included as a \<script\> element. Base85 relies on the same principle as Base64, but its overhead is smaller (typically 1/4 against 1/3). Base85Custom is a Base85 coding with a custom characters set, compatible with the HTML allowed characters.
```HTML
<qwi-div src=”data:image/qwi;base64,UVdJIQAKAOwBAAAAbAEAAAAAIAAgAAAAI0NPRGQBAACFA14BAAAAAaD9UwBwGqjuB6ACz8FzYLUX7AdWKipTwZMwFViBFVbcDc+B33Og4gcAKgAAACoAwEnASQDcCVZ7gdUR4Q7wYggreI3KuwHVqrvhP9zcBr4o6LCacBpAAEBAADzESJbNKT3CIE8Pv1QsWNDZMiB30MHqb9IeAJmg66k8fZ1FART9zPBinXUfinKCcFQyLymc4k1+CMRFKde1Hfg1BGacVqM7yn3wCSj+xihjlB3LJoDnDW+w7cGH4WukU1Z2lFTbYRjbPxUkQff464ifCFepozj+Lwt5oq0A5NkIenSGRBinlnqMg2niJm9YgWJDWj0LgBQ9qXiTpEvvUi+jeLONecTKGKzQjvMGTWto6C6iMEzqIuE0WUUG+EEYt5z9kYT0ogqnNOXKqr4PS4Ty7d2VicS2fe+cS9O1zvu45qFYPOut6a3TFGk5sSKP5ledNzX4H275KQOBHBlnAEVsAABsAAAAIAAgAAAAAAADgAAABwDw5JNPQoASTyBBCwAAAExheQBUAAAAgQYCAQBGAAAAXd0FevEuACMEIwQTAjPGCLFrjTEjBAAAAAAAAAAAAADAhAAAAAAAAAAAAAAAAAAAAADAhAANAAAA6JMfc4xG/CGfult2PABvEg/m”> </qwi-div>
```
```HTML
<qwi-div src=”data:image/qwi;base85Custom,0,2cEh;sp>Gt(((()(((,@(+K>H((((H=y46w(((,8(MEre(CC1)(0ypotco,JjU@hLbA).sC_>{4f3Kn<DBCUYnmE6Gonz0f*UKJ{(()QRed<oh(/qz{O^JP5pD_~rSy-z(9yexeC_>{Gz2RqGwfu1tI|=~E(CFpSv0Qhr8nB5@QP0)NB*UYFyIr0)P7~zbyTJ]LYS5txh4;/L-X,(8*80/*wlm^s)_ieyYP]Vop>I>)ZWor>RH[VXgN,lC]uDn*V47T*:QT*7I_=KaxwvdyPTnpT92E/s@nyj6ad3Y12,7*zT>HYxY_7c^uKdRijtrRuSXN;F=)LUh^2~J<32ee=2ZWWHV;RJw,nJs_rw7ZTTx,]Aq)7.US31h[dOd=gn77d]U9Y2McB:7a<|HJs6VnBjGA]~j^PjUd^jJ3LpY:GeH[{hR[5W,svMnE=tf:j7,w*]oJV<B4A0f0uV(DVD9rD,;KIQ_9QOPGz(3(6o((+o/((()?(+K>h!((,UVqYC4ZQ:t,x<w6y@((((3(4y(O((((|(CUP]((*Pn)s:Nh(-(lm)D)+vgcYa7UNNk0((MU+!!(663m!!!ed;F>()HwdWU]|O>aBJ8c{A6K(.NM6qwy0J”></qwi-div>
```
### 1.1.3 Array of URLs
To use the progressive loading feature of QWI, this is the way to use. Whether you use the get_file.php provided with the lib, or prefer to use an already split QWI, src must be set as an array of URLs, with target files correctly ordered on the layers point of view. Please refer to the get_file.php chapter to learn how to use it.
The array shall be JSON compatible. Therefore, it is necessary to set strings with double quotes. 
```HTML
<qwi-div src=’[“/images/mybeautifulimage_part1.qwi”, “/images/mybeautifulimage_part2.qwi“]’> </qwi-div>
```
```HTML
<qwi-div src=’[“get_file.php?end=2&name=/images/mybeautifulimage.qwi”, “get_file.php?start=1&name=/images/mybeautifulimage.qwi”]’><qwi-div>
```
## 1.2 Attribute : canvas
This attribute allows to display the QWI file content on an existing canvas. If used, it shall be set to a valid DOM canvas object Id. Otherwise, a \<canvas\> will be created and added to the DOM.
```HTML
<canvas id=”mycanvas”></canvas>
<qwi-div src=”myfile.qwi” canvas=”mycanvas”></qwi-div>
```
## 1.3 Attribute : ancestor
ancestor parameter indicates which \<qwi-div\> the actual is derived from. This mainly allows to use the partial loading feature of QWI, but also to save the computing time of the ancestor in the decoding process of the view.  
Let’s consider you want to get a thumbnail of a picture, and when user clicks on it, a pop-up opens with a full size of this same picture. QWI offers the possibility to get these two (or more) views from the same file, and to load only the needed data when necessary.  
If the ancestor has loaded the full file, the src attribute of the new item can be omitted.  
The ancestor shall be identified by its id string.
```HTML
<qwi-div id=”#1” src=”get_file.php?endw=300&name=images/mybeautifulimage.qwi”> </qwi-div>
<div class="popup">
  <qwi-div id="#2" ancestor=”#1” src=”get_file.php?startw=300&name=/images/mybeautifulimage.qwi” noautoload> </qwi-div>
</div>
<script>
    document.getElementById("#1").onclick = function(){
        QWI.load(document.getElementById("#2"));
    };
</script>
```
## 1.4 Attribute : settings
settings attribute controls different aspects of the decoding and rendering. The table below enumerates the different available settings.  

|Name|Default value|Description|
|----|:-----------:|-----------|
|loop|1|animation loops if not 0|
|autoPlay|1|automatically plays animation if not 0|
|waitItemsToPlay|0|wait that x elements/frames are decoded before playing an animation (first frame will be displayed anyway)|
|substitute|1|substitute the canvas to the qwi-div if not 0 (qwi type < 4)|
|itemsToDecode|0|number of items to decode (0 = all)|
|lowPriority|0|On a multi-core platform, this will limit the number of decoding processes if set to none null value|
|resolutionDrop|0|resolution to display (0 is full size, n will be 1/2n smaller on both directions)|
|maxWidth|undefined|select a resolution from a requested maximum width|
|maxHeight|undefined|select a resolution from a requested maximum height|
|previewDrop|0|resolution to display as a preview, while the resolutionDrop one is decoded (previewDrop > resolutionDrop). Preview |may be used with large images/animations.|
|previewWidth|undefined|auto select a resolution to preview from a requested maximum width|
|previewHeight|undefined|auto select a resolution to preview from a requested maximum height|
|showProgress|false|show a decoding progress bar in preview|
|DisplayedPages|0|number of pages to display, 0 for all (qwi type = 4)|
|editString|"Enter value of field "|help tag to show when editing a document field (qwi type = 4)|
```HTML
<qwi-div src=”images/mybeautifulanimation.qwi” settings=’{“loop”:0,”autoPlay”:0}’>
```
## 1.5 Attribute : noautoload
noautoload simply avoids the specific \<qwi-div\> to be automatically decoded when page loads. This implies the load operation to be done through a javascript call to pQWI.load() function. 
```HTML
<qwi-div id=”myqwi” src=”/images/mybeautifulimage.qwi” noautoload></qwi-div>
<script>QWI.load(document.getElementById(“myqwi”));</script>
```
## 1.6 Attribute : script
This attribute allows to pass a script as a JSON object. It will override integrated script if any. This is mainly useful to debug a script before integrating it in a QWI file.  
The table below shows the variables that can be set.

|Name|Type|Description|
|----|----|-----------|
|type|integer in 1 to 4|Overrides internally defined QWI type|
|nbScenes|integer| Sets the number of scenes of an animation|
|nbFrames|array of integers|Sets the number of frames per scene|
|createobjects|string|Sets the [createobjects](#341-method--createobjectsresolutiondrop) function|
|framesequence|string|Sets the [framesequence](#342-method--framesequence) function|
```HTML
<qwi-div src=”/images/mybeautifulimage.qwi” script='{"type":1}'></qwi-div>
```
# 2 Events
The table below lists the different available events. They all are DOM level 3 standard events (mostly from media events), but note that their meaning may differ from the standard.

|Name|Firing time|
|----|-----------|
|loadstart|Immediately after processing begins|
|loadeddata|After whole source data reception|
|load|When characteristics are knows (type, dimensions, frames,...)|
|loadend|Once all decoding operations are over|
|canplay|When waitItemsToPlay frames were decoded (animations only)|
|progress|When a frame/image was displayed|
|ended|When image displayed or each time last frame displayed or document rendering ended|
|play|When playing starts (animations only)|
|pause|When playing stops (animations only)|
|seeked|When a seek operation was performed (animations only)|

Actions may be attached to these events by usual methods.
# 3 JS interface
qwiDec-0.10.0(-min).js library defines structure pQWI. This structure itself has a child structure called pqwi. The latter is for each item you add to the document, via the DOM or via JavaScript function call, while pQWI manages the global QWI thing.  
In this chapter will describe the different public properties and methods available through pQWI & pqwi. QWI is the instance of pQWI created by the library, while qwi is the reference to the current pqwi when in methods.
## 3.1 pQWI public methods
The table below gives an overview of the different pQWI public methods available.

|Name|Use|
|----|---|
|[reset](#311-method--pqwireset)|Reset the pQWI structure|
|[load](#312-method--pqwiloadobject-attributes)|Load a specified or any unloaded <qwi-div>|
|[reload](#313-method--pqwireloadhqwi--attributes)|Reload the specified pqwi with new settings|
|[New](#314-method--pqwinewattributes)|Create (and load) a pqwi without adding a <qwi-div> to the document|
|[free](#315-method--pqwifreehqwi--removedom)|Remove a pqwi, and optionally the attached DOM element|
|[find](#316-method--pqwifindobject)|Find a pqwi from its attached DOM element|
|[get](#317-method--pqwigethqwi)|Get a pqwi object structure from its handle|
|[destroy](#318-method--pqwidestroy)|Cleanly clear the whole pQWI structure and its pqwi childs|

### 3.1.1 Method : pQWI.reset()
**purpose**  
This method allows to do a general reset of the whole pQWI instance. It will stop any unterminated decoding process, stop any animation playing, etc...  
**Arguments**  
None.  
**Returns**  
Nothing.  
**Usage**  
If you dynamically change the whole content of you document, there may be some decoding or animation in progress. Calling this method will stop everything (related to QWI).  
```JavaScript 
QWI.reset();
```
### 3.1.2 Method : pQWI.load([object][, attributes])
**Purpose**  
This method fires the processing of every unloaded <qwi-div> DOM object with no argument, and only the given one, otherwise.  
**Arguments**  
`object`: optionally, a DOM object reference  
`attributes`: optionally, a JSON object defining a set of new attributes.  
**Returns**  
Nothing.  
**Usage**  
If you dynamically add <qwi-div> objects to the document at run time, instantiate some with the noautoload attribute or instantiate some others after the library reference, it is necessary to call this function. You may choose which particular one to process, or call the function with no argument to load every added ones.
```JavaScript
QWI.load(document.getElementById(“myqwidiv”), 
		{“src”:”myimage.qwi”,”settings”:{“substitute”:0},”class”:”fullscreen”});
```
### 3.1.3 Method : pQWI.reload(hqwi [, attributes])
**Purpose**  
This method reloads an already processed pqwi, presumably with new attributes.  
**Arguments**  
`hqwi`: a pqwi handle, as returned by pQWI.get() or pQWI.New() methods.  
`attributes`: optionally, a JSON object defining a set of new or modified attributes.  
**Returns**  
Nothing.  
**Usage**  
This method is useful when you want to change a parameter of a given pqwi that modifies the rendering.
```JavaScript
QWI.reload(QWI.find(getElementById(“myqwidiv”)), {“canvas”:getElementById(“mynewcanvas”), “settings”:{"resolutionDrop":0}});
```
### 3.1.4 Method : pQWI.New([attributes])
Please care the typo.  
**Purpose**  
This function creates a new pqwi object independent of any DOM object.  
**Arguments**  
`attributes`: optionally, a JSON object defining a set of attributes  
**Returns**  
A handle associated to the created pqwi structure.  
**Usage**  
This method may be called to create a pqwi element purely in the JavaScript space. The displaying may be set on an existing canvas.
```JavaScript
var myqwi = QWI.New({id:”myqwiid”, src:”myimage.qwi”, 								     canvas:document.getElementById(“mycanvas”)}); 
```
### 3.1.5 Method : pQWI.free(hqwi [, removeDOM])
**Purpose**  
This method will stop any activity on the given pqwi instance, and will delete it. The related DOM object(s) may optionally be removed too.  
**Arguments**  
`hqwi`: a pqwi handle, as returned by pQWI.New() or pQWI.get().  
`removeDOM`: optionally, a non-zero value.  
**Returns**  
Nothing.  
**Usage**  
This definitely is the method you should call when willing to dynamically remove a <qwi-div>, since removing it from the DOM does not release the attached processes and memory.  
You may also call it after a manual creation of a pqwi instance with pQWI.New().
```JavaScript
QWI.free(QWI.find(document.getElementById(“myqwidiv”)), 1);
```
### 3.1.6 Method : pQWI.find(object)
**Purpose**  
This method finds the pqwi instance attached to a given DOM object.  
**Arguments**  
`object`: the DOM element reference.  
**Returns**  
A handle associated to the pqwi structure.  
**Usage**  
Use this method when you need to get the a particular pqwi instance.
```JavaScript
QWI.find(document.getElementById(“myqwi”));
```
### 3.1.7 Method : pQWI.get(hqwi)
**Purpose**  
This method returns the pqwi instance referenced by its handle.  
**Arguments**  
`hqwi`: the handle of the pqwi.  
**Returns**  
A pqwi structure.  
**Usage**  
Use this method when you need to launch pqwi methods.
```JavaScript
QWI.get(QWI.find(document.getElementById(“myqwi”)));
```
### 3.1.8 Method : pQWI.destroy()
**Purpose**  
This method stops any activity linked to the library, and totally deletes a pQWI instance.  
**Arguments**  
None.  
**Returns**  
Nothing.  
**Usage**  
This method shall be called before unloading the document. It is automatically called in such conditions by the library itself, but for some reason, you might do it manually (say if you do not need anything more from the library in the course of the document life).  
## 3.2 pqwi public properties
The table below lists the public properties of pqwi structure. They can be read to get some information about the linked image/document.

|Name|Description|
|----|-----------|
|object|Attached DOM object|
|type|QWI type (1 : single image, 2 : multilayer/animation, 3 : slideshow, 4 : document)|
|nbItems|number of image objects in the file (this may or not be equal to nbFrames)|
|nbReadyViews|number of image objects decoded so far for each (sub)resolution index (QWI order: 0 is the smaller)|
|width|image/animation width (only valid when type < 3)|
|height|image/animation height (only valid when type < 3)|
|topDrop|(sub)resolution decoded (only valid when qwi type < 3)|
|topLayer|max resolution index available in the QWI file (qwi order: 0 is the smaller; only valid when type < 3)|
|maxDrop|max resolution Drop (differs from topLayer only when file is split)|
|split|split QWI file flag (if non null, some other files are required to get full resolution)|
|frame_idx|index of the current frame in the current scene (only valid when qwi type = 2)|
|scene_idx|index of the current scene (only valid when qwi type = 2)|
|nbFrames|table of frames numbers in scenes (only valid when qwi type = 2)|
|nbScenes|scenes number (only valid when qwi type = 2)|
|playing|play(1)/pause(0) animation playing state|
|pages|number of pages in document (type = 4)|
|currentPage|currently displayed page number (type = 4)|

## 3.3 pqwi public methods
The table below sums up the pqwi public methods

|Name|Use|
|----|---|
|[reset](#331-method--pqwireset)|Reset the pqwi structure|
|[load](#332-method--pqwiload)|Launch file processing|
|[play_pause](#333-method--pqwiplay_pausevalue)|Play/pause an animation|
|[rewind](#334-method--pqwirewindframe-scene)|Rewind an animation|
|[goToPage](#335-method--pqwigotopagepage)|Show a given document page|
|[setStyle](#336-method--pqwisetstylestyle-name)|set a CSS style of document|

### 3.3.1 Method : pqwi.reset()
**Purpose**  
This methods resets a pqwi structure.  
**Arguments**  
None.  
**Usage**  
You may call this method if ever you need to manually reset a particular pqwi structure.  
### 3.3.2 Method : pqwi.load()
**Purpose**  
This method initiates file downloading, decoding and displaying.  
**Arguments**  
None.  
**Usage**  
You may call this method to process an images dynamically added to the DOM or placed after the library reference.  
```JavaScript
QWI.find(document.getElementById(“myqwi”)).load();
```
### 3.3.3 Method : pqwi.play_pause([value])
**Purpose**  
Without an argument, this methods toggles an animation playing state. With a value as argument, it will set it the latter to the requested state.  
**Arguments**  
`value`: optionally, the value (0/false or 1/true) you want to set playing to.  
**Usage**  
You may call this method on a user action to control an animation playing state.  
### 3.3.4 Method : pqwi.rewind([frame [,scene]])
**Purpose**  
Without an argument, this method will rewind an animation to the first frame. With a value as argument, it will go to the frame designated by this value.  
**Arguments**  
`frame`: optionally, a frame number to go to. If not defined, go to frame 0 of scene 0.  
`scene`: optionally, a scene number to go to. If not defined, got to frame 'frame' of scene 0.  
**Usage**  
You may call this method on a user action. With a non-zero argument, since animations are not videos, you must be aware that the visual result may be inconsistent, depending on the way the animation is build.
### 3.3.5 Method : pqwi.goToPage(page)
**Purpose**  
This method allows to reach a particular page when the QWI file is a document.  
**Arguments**  
`page`: a page number to go to.  
**Usage**  
You may call this method on a user request to go to first, previous, next, last or given page.
### 3.3.6 Method : pqwi.setStyle(style, name)
**Purpose**  
This method allows to set or modify a CSS style of a QWI document.  
**Arguments**  
`style`: a string defining the CSS style.  
`name`: the name of the style to set/modify.  
**Usage**  
This may be used to customize document rendering, since the content is sandboxed for security reasons and then, not modifiable through the DOM.

## 3.4 pqwi custom private methods
This chapter will discuss the private methods that a designer has to define (waiting for dedicated tools to do it) to create advanced/optimized files. Being private, they cannot be manually launched.  
Their definition can be done through a script included in the file, or through the script attribute.  
For security reasons, these methods execution is sandboxed. Therefore, they cannot access pqwi properties, variables or methods, nor DOM.

|Name|Description|
|[createobjects](#341-method--createobjectsresolutiondrop)|Synthetic objects creation|
|[framesequence](#342-method--framesequence)|Animation advanced scenario|

### 3.4.1 Method : createobjects(resolutionDrop)
If you need to draw synthetic objects on the canvas, like text or forms, you may define this function.
**Call**  
This method is called at load time.  
**Arguments**  
`resolutionDrop`: the resolution to build objects for. 0 means full resolution, 1 means half scale, 2 means quarter scale, etc...  
**Returns**  
Nothing.  
**Howto**  
- First, create a canvas element with document.createElement(‘canvas’). ‘document’, here is not the page but an invisible sandboxed iframe.
- Set canvas dimensions according to resolutionDrop
- Then, draw an object on this canvas (scaled by resolutionDrop).
- Call method makeObject(canvas, object_index, resolutionDrop), where canvas is the canvas you drew, object_index an index you choose higher than the the number of images in your file and you will have to refer to when defining framesequence.
- Repeat the 3 previous steps for each object you want to create, and increase the object_index.
```JavaScript
{
  "createobjects": "function  (resolutionDrop) {\
      /*let’s create a canvas*/ \
      var c = document.createElement('canvas');\
      var ctx = c.getContext('2d');\
      /*and set its dimensions*/ \
      c.width = 720>>resolutionDrop;\
      c.height = 100>>resolutionDrop;\
      /*let’s draw some text */ \
      ctx.font= (30>>resolutionDrop) + 'px Verdana';\
      var gradient=ctx.createLinearGradient(0,0,c.width,100);\
      gradient.addColorStop('0','magenta');\
      gradient.addColorStop('0.5','blue');\
      gradient.addColorStop('1.0','red');\
      ctx.fillStyle=gradient;\
      ctx.fillText('THIS TEXT WAS GENERATED',0,50>>resolutionDrop);\
      /*finally, call makeObject method (say we have 10 images in the file)*/ \
      makeObject(c, 10, resolutionDrop);\
  }"
}
```
### 3.4.2 Method : framesequence()
This method is called to define the rendering scenario, mainly for animations, but a fixed image is nothing else than an animation with a unique frame.  
A scenario is made of a set of scenes, each scene is made of a set of frames, and each frame is a combination of image objects, those encoded in the file and/or those created with createobjects custom method, optionally modified (translated, scaled, ...).  
Each object is identified by its index (order in the file from 0 for encoded images, and as set by  object_index in makeObject call in createObjects).  
**Call**  
framesequence is called once at load time.  
**Arguments**  
None.  
**Returns**  
This method shall return an object built according to the following rules:  
- Returned object is an array of qwi.nbScenes elements. Let’s call it retArray.
- Each element retArray[scene] of retArray is an array of qwi.nbFrames elements.
- Each element retArray[scene][frame] of retArray[scene] is an object defining duration, next, sequence.
- retArray[scene][frame].duration is an integer defining the time the frame lasts in milliseconds
- retArray[scene][frame].next defines the next scene index (only cares when frame is the last one of scene)
- retArray[scene][frame].sequence is an array of as many elements as required to define the frame, in the background to foreground order.
- retArray[scene][frame].sequence[n] is an object defining o, m.
- retArray[scene][frame].sequence[n].o defines the image index (in the file or set by object_index in createObject call) that has to be drawn
- retArray[scene][frame].sequence[n].m sets a modifier for the object, and this is an object (optionally) defining s, k, t, r, o, c, z.
- retArray[scene][frame].sequence[n].m.s is a 2 dimensions scale to apply [scaleX,scaleY]
- retArray[scene][frame].sequence[n].m.k is a 2 dimensions skew to apply [skewX, skewY]
- retArray[scene][frame].sequence[n].m.t is a 2 dimensions translation to apply [offsetX, offsetY]
- retArray[scene][frame].sequence[n].m.r is a rotation in degrees to apply (centered on the object center)
- retArray[scene][frame].sequence[n].m.o is the opacity.
- retArray[scene][frame].sequence[n].m.c is a combination flag (1 draws over, 0 clears and draws (default))
- retArray[scene][frame].sequence[n].m.z is a 4 dimensions zone of the object to draw [left, top, right, bottom]
```JavaScript
// We show here the JSON object as it has to be written in the included script 
{
  "nbScenes":4,
  "nbFrames":[15,15,15,15],
  "framesequence": "function () {\
    /*this function computes a translation according to scene and frame indexes and adds offsets x & y */ \
    function xy(s, f, x, y) {\
        return s == 3 ? [x+3, y+31-2*f] : s == 2 ? [x+31-2*f, y+31] : s == 1 ? [x+31, y+3+2*f] : [x+3+2*f, y+3];\
    }\
   /*define returned array*/ \
    var retArray=[];\
    /*there will be 4 scenes (indexed by s) /*\
    for (var s = 0; s < 4; s++) {\
      retArray[s] = [];\
      /*define each frame (indexed by f) of each scene*/ \
      for (var f = 0; f < 15; f++) {\
        retArray[s][f] = {duration: f ? 80 : 2000, sequence:[], next: f == 14 ? (s+1)%4 : s};\
        /*define objects sequence to build frame*/ \
        retArray[s][f].sequence = [{o:0}, /*background*/ \
                              {o:1, m:{c:1, t:xy(s, f, 0, 0)}},\
                              {o:1, m:{c:1, t:xy((s+2)%4, f, 0, 0)}},\
                              {o:1, m:{c:1, t:xy((s+1)%4, f, 270, 0)}},\
                              {o:1, m:{c:1, t:xy((s+3)%4, f, 270, 0)}},\
                              {o:1, m:{c:1, t:xy((s+1)%4, f, 0, 270)}},\
                              {o:1, m:{c:1, t:xy((s+3)%4, f, 0, 270)}},\
                              {o:1, m:{c:1, t:xy(s, f, 270, 270)}},\
                              {o:1, m:{c:1, t:xy((s+2)%4, f, 270, 270)}},\
                              {o:2, m:{c:1, t:xy(s, f, 0, 0)}},\
                              {o:2, m:{c:1, t:xy((s+1)%4, f, 0, 0)}},\
                              {o:2, m:{c:1, t:xy((s+1), f, -135, 135), r:-90}},\
                              {o:2, m:{c:1, t:xy((s+2)%4, f, -135, 135), r:-90}},\
                              {o:2, m:{c:1, t:xy((s+2)%4, f, 0, 270)}},\
                              {o:2, m:{c:1, t:xy((s+3)%4, f, 0, 270)}},\
                              {o:2, m:{c:1, t:xy((s+3)%4, f, 135, 135), r:-90}},\
                              {o:2, m:{c:1, t:xy(s, f, 135, 135), r:-90}}];\
      }\
    }\
    return retArray;\
  }"
}