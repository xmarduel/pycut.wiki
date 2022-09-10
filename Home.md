<h2>PyCut</h2>

**Warning: PyCut is still in early stage and ~~rapid development~~, the software is completely beta (but usable).**

<p><strong>PyCut</strong> is a clone of <strong>jsCut</strong>, the excellent (at least for beginners) 
CAM, web-based programm, that takes as input svg files and generates G-Code. 
So why this rewrite ?</p>

<p>One reason is: I wanted the spindle control (M3/M5) codes inside 
the generated g-code. It is worth a rewrite!</p>

<p>So it begins as a "fun" project, in order to understand how a G-code generator
works, and how easy (or hard) it is to achieve. Well, it is not so easy 
(but stealing jsCut code helps). And I learned about jsCut through the 
<a href="https://cncphilosophy.com/svg-to-G-Code">CnC Philosophy</a> pages.</p>

<p>By the way,I began to use <strong>jsCut</strong> because <strong>Easel</strong> (for beginners too),
although free, makes limitations (among others) on the choices of the fonts
- which is quite a shame...</p>

<p>So <strong>PyCut</strong> is written in python, with the GUI with PySide6. Python-3.10 is mandatory because of the new python annotations which are
not backwards compatible. 
The toolpaths are calculated with the <strong>Shapely</strong> library. <strong>Shapely</strong> had been with no doubt superior than the ClipperLib for separating tabs (line/polygon intersection). But moving from ClipperLib to Shapely has been a (very) tough job. This is due to my inexperience but also to the fact that Shapely is, well, strange. One function may returns different structure type: For example, polygons intersection may return a "Polygon", or a "MultiPolygon", or something else, or even something else again. Ok I understand the principe, but why not return per default a list of "Geometries". Because the user at the end of the day has to check anyway which type of object is returned for further processing. This is maybe the reason why the Shapely doc indeed does not indicate what the functions are actually returning... Further, Shapely may return "invalid" structures, or non-oriented Polygons (when input was "oriented") and so on and so on.</p>

<p>All in all, Shapely is far less forgiving than ClipperLib, and because of this I have certainly introduced in this version a lot of new bugs. But the dependency on ClipperLib is gone, so hopefully more users can discover (the bugs of) <strong>PyCut</strong>. When running <strong>PyCut</strong>, please observe the console output for possible exceptions...</p>

<p>Positive thing about <strong>Shapely</strong>, this has to be pointed out, is that the programmer has full control over everything, so things can be fixed/improved, so thank you <strong>Shapely</strong> in all cases.</p>

<p>Hopefully there will be users that will be able to contribute (and fix problems). There is a developper doc for 
this purpose (<span style="color:#ff0080">TODO</span>)</p>

<p>The excellent things from <strong>jsCut</strong> are (among others):</p>
<ul>
  <li>a great svg viewer, with an API to add svg path(s) to the viewer content:
	  <ul>
	    <li>in black the regions of the geometry that will be affected</li>
	    <li>in green the calculated toolpaths</li>
	  </ul>
  </li>
  <li>a great gcode simulator -in webgl-</li>
  <li>the CAM stuff, based on the Clipper library (simple enough for me)</li>
</ul>

<p>So the idea is the following:</p>
<ul>
  <li>MainWindow in PySide <span style="color:#00a000"> DONE</span></li>
  <li>in PySide, display the SVG viewer stuff (QGraphicsView with SvgItem) <span style="color:#00a000"> DONE (geometry previews, toolpaths, tabs)</span></li>
  <li>in PySide, display the WebGL stuff (QEngineView)<span style="color:#00a000"> DONE</span></li>
  <li>Tool paths generation <span style="color:#00a000"> DONE</span></li>
  <li>Tabs handling <span style="color:#00a000">DONE </span></li>
  <li>G-Code generation with spindle control (actually absent in <strong>jsCut</strong> -wow! what a feature!-) <span style="color:#00a000">DONE</span></li>
  <li>G-Code viewer (as in Candle)<span style="color:#00a000"> DONE</span></li>
</ul>

<p>After that</p>
<ul>
  <li>Migrating WebGL stuff to "native" python (QtOpenGL) ? well the jsCut stuff is excellent and is actually embeded in PyCut through QWebEngine</li>
  <li>or using opencamlib (they say its ok but the GUI has to be done by the client app) <span style="color:#ff0080">TODO</span></li>
</ul>

<p>Then</p>
<p>It should not be necessary to pass to PyCut svg with only "paths" svg elements. All svg elements</p>
<ul>
  <li>&lt;rect&gt; DONE</li>
  <li>&lt;circle&gt; DONE</li>
  <li>&lt;ellipse&gt; DONE </li>
  <li>&lt;polygon&gt; DONE </li>
  <li>&lt;line&gt; DONE</li>
  <li>&lt;polyline&gt; DONE</li>
</ul> 
<p> should be loadable (as well as &lt;path&gt; of course) DONE thanks to svgpathtools stuff. </p>

<ul>
<li>The &lt;text&gt; elements still have to be exported as path. There is an utility in PyCut for this which is still experimental : IN PROGRESS!</li>
<li>Shapes/paths items defined in the defs and used through the <strong>&lt;use&gt;</strong> tag, with or without transformations ? IN PROGRESS! There is a second utility in PyCut to resolve these items, which could be integrated right into PyCut transparently to the user.</li>
</ul>