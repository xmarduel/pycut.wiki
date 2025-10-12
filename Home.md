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

<p>So <strong>PyCut</strong> is written in python, with the GUI with PySide6. 
Python-3.10 is mandatory because of the new python annotations which are not backwards compatible. 
Reading/discretization of the SVG paths is done with the <strong>svgelements</strong> python module.
The toolpaths are calculated with the <strong>Shapely</strong> library or the <strong>HSM_nibbler</strong>
library.</p>

<p>The excellent things from <strong>jsCut</strong> are (among others):</p>
<ul>
  <li>a great svg viewer, with an API (snap.js) to add svg path(s) to the viewer content:
	  <ul>
	    <li>in black the regions of the geometry that will be affected</li>
	    <li>in green the calculated toolpaths</li>
	  </ul>
  </li>
  <li>a great gcode simulator -in webgl-</li>
</ul>

<p>So the idea is the following:</p>
<ul>
  <li>MainWindow in PySide <span style="color:#00a000"> DONE</span></li>
  <li>in PySide, display the SVG viewer stuff (QGraphicsView with SvgItem) <span style="color:#00a000"> DONE (geometry previews, toolpaths, tabs)</span></li>
  <li>in PySide, display the WebGL stuff (QWebEngineView)<span style="color:#00a000"> DONE</span></li>
  <li>Tool paths generation <span style="color:#00a000"> DONE</span></li>
  <li>Tabs handling <span style="color:#00a000">DONE </span></li>
  <li>G-Code generation with spindle control (actually absent in <strong>jsCut</strong> -wow! what a feature!-) <span style="color:#00a000">DONE</span></li>
  <li>G-Code viewer (as in Candle)<span style="color:#00a000"> DONE</span></li>
  <li>G-Code simulation (as in JsCut)<span style="color:#00a000"> DONE</span></li>
</ul>

<p>After that</p>
<ul>
  <li> using opencamlib / cutsim for gcode simulation ? (but it seems it uses linuxCNC gcode interpreter to eval the path, so maybe linux only) <span style="color:#ff0080">POSTPONED</span></li>
  <li> toolpaths calculated with opencamlib ? </li>
</ul>

<p>Then</p>
<p>It should not be necessary to pass to PyCut svg with only "paths" svg elements. All svg shapes</p>
<ul>
  <li>&lt;rect&gt; DONE</li>
  <li>&lt;circle&gt; DONE</li>
  <li>&lt;ellipse&gt; DONE </li>
  <li>&lt;polygon&gt; DONE </li>
  <li>&lt;line&gt; DONE</li>
  <li>&lt;polyline&gt; DONE</li>
</ul> 
<p> should be loadable (as well as &lt;path&gt; of course) DONE thanks to svgelements stuff. </p>

<ul>
<li>The &lt;text&gt; elements still have to be exported as path. There is an utility in PyCut (<strong>svgtext2svgpath.py</strong>) for this which is still experimental and could be integrated into PyCut: IN PROGRESS!</li>
<li>Shapes/paths items defined in the defs and used through the <strong>&lt;use&gt;</strong> tag, with or without transformations ? IN PROGRESS! There is a second utility in PyCut <strong>svgresolver.py</strong> to resolve these items, which could be integrated right into PyCut transparently to the user.</li>
</ul>