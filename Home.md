<h2>PyCut</h2>

**Warning: PyCut is still in early stage and rapid development, the software is completely beta (but usable).**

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

<p>So PyCut is written in python, with the GUI with PySide6. I actually use Python-3.9. 
The Python version can be of importance for the Clipper SWIG wrapper on MS windows. It seems different versions of python
load DLLs differently. In all cases, for Python-3.9 it seems that some mingw64 libs are required alongside the 
generated .pyd wrapper (setting the PATH did not help). 
These few libs have been pushed in the repository. I did not try wrappers for linux/macos.</p>

<p>Hopefully there will be users that will be able to contribute. There is a developper doc for 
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
  <li>in PySide, display the SVG viewer stuff (QGraphicsView with SvgItem) <span style="color:#00a000"> DONE (tabs, geometry previews, toolpaths)</span></li>
  <li>in PySide, display the WebGL stuff (QEngineView)<span style="color:#00a000"> DONE</span></li>
  <li>Tool paths generation (lot of js code to understand) <span style="color:#00a000"> DONE</span></li>
  <li>Tabs handling <span style="color:#00a000">DONE </span> (handled differently than is jsCut)</li>
  <li>G-Code generation with spindle control (actually absent in <strong>jsCut</strong> -wow! what a feature!-) <span style="color:#00a000">DONE</span></li>
  <li>G-Code viewer (as in Candle)<span style="color:#00a000"> DONE</span></li>
</ul>

<p>After that</p>
<ul>
  <li>Migrating WebGL stuff to "native" python ? (QtOpenGL) <span style="color:#ff0080">TODO</span></li>
  <li>or using opencamlib (they say its ok but the GUI has to be done by the client app) <span style="color:#ff0080">TODO</span></li>
</ul>

<p>Then</p>
<p>It should not be necessary to pass to PyCut svg with only "paths" svg elements. All svg elements</p>
<ul>
  <li>&lt;rect&gt;</li>
  <li>&lt;circle&gt;</li>
  <li>&lt;ellipse&gt;</li>
  <li>&lt;polygon&gt;</li>
  <li>&lt;line&gt;</li>
  <li>&lt;polylines&gt;</li>
</ul> 
<p> should be loadable (as well as &lt;path&gt; of course). The &lt;text&gt; elements have to be exported as path as well.</p>
<p> Inkscake export to paths could be used internally (transparently to the user), so the "problem" would be resolved.</p>
<p>By the way, such an export keeps the possible elements transformations, and PyCut <strong>needs</strong> paths without transformations.</p>

<p>This problem is anyway already present in PyCut. The Inkscape user has to resolve the existing transformations. 
A way to do this is to group/ungroup the items with transformations inside the Inkscape GUI.</p>