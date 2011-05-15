 h1. jquery.mb.bgndGallery

[[ http://dl.dropbox.com/u/1976976/gitHub//mb.bgndGallery.jpg ]]

With this jQuery plugin you can make suggestive slide show of images as background of your page; the images will adapt their size to the window size fitting always at the best.
You can either navigate the gallery with your keyboard or with a control panel displayed where you whant in the page.  

h2. go to "demo page":http://pupunzi.com/#mb.components/mb.bgndGallery/bgndGallery.html
go to "blog page":http://pupunzi.open-lab.com/mb-jquery-components/mb-bgndGallery/

h2. JS call for the menu:
<pre><code>
$.mbBgndGallery.buildGallery({
	containment:"body",
	timer:4000,
	effTimer:2000,
	controls:"#controls",
	grayScale:false,
	// If your server allow directory listing
	folderPath:"elements/",
	// else:
	/*images:[
	 "elements/1.jpg",
	 "elements/2.jpg",
	 "elements/3.jpg",
	 "elements/4.jpg",
	 "elements/5.jpg"
	 ],*/
	onStart:function(){$("#controls .play").hide();$("#controls .pause").show();},
	onPause:function(){$("#controls .play").show();$("#controls .pause").hide();},
	onPlay:function(opt){$("#controls .play").hide();$("#controls .pause").show();},
	onChange:function(idx){}, //idx=the zero based index of the displayed photo
	onNext:function(opt){},   //opt=the options relatives to this component instance
	onPrev:function(opt){}   //opt=the options relatives to this component instance
});
</code></pre>

h2. HTML constructor for the BODY:

If the "containment" of gallery is not the body than you need to define a DOM element where the gallery will be inserted.

<pre><code>
<div id="wrapper"></div>
</code></pre>

h2. HTML constructor for the controls:

<pre><code>
<div id="controls">
	<div class="pause">pause</div>
	<div class="play">play</div>
	<div class="prev">prev</div>
	<div class="next">next</div>
	<div class="counter"></div>
</div>
</code></pre>
 
h2. Parameters:

<b>containment</b> (string) - The selector of the element where the gallery will be inserted
<b>folderPath</b> (string) - The path of the folder where inages are placed (only if the server allow listing) 
<b>images</b> (array) - an array containing the path of each images displayed
<b>controls</b> (string) - The selector of the element where the controls will be inserted
<b>effect</b> (JSON object) - To define how images will enter and exit from the gallery
             //{enter:{left:0,opacity:0},exit:{left:0,opacity:0}, enterTiming:"ease-in", exitTiming:"ease-in"},
<b>timer</b> (int) - the value in millisecond for the display duration
<b>effTimer</b> (int) - the value in millisecond for the transaction duration
<b>raster</b> (string or false) - The path to the raster image, if the gallery has a raster overlay smaller images are better displayed //"inc/raster.png"
<b>autoStart</b> (boolean) - define if the gallery should start once initialized
<b>grayScale</b> (boolean) - define if the gallery should be displayed black and white
<b>activateKeyboard</b> (boolean) - define if the gallery should be navigable via keyboard
<b>preserveTop:</b> (boolean) - define if the images should preserve their top position or centered
<b>onStart</b> (function()) - a callback shooten once the gallery start
<b>onChange</b> (function(idx)) - a callback shooten once the image change "idx" is the index of the displayed image
<b>onPause</b> (function()) - a callback shooten once the gallery pause
<b>onPlay</b> (function(opt)) - a callback shooten once the gallery play. "opt" is the options of the actual gallery; useful to change parameters n the fly
<b>onNext</b> (function(opt)) - a callback shooten once NEXT event is invoked. "opt" is the options of the actual gallery; useful to change parameters n the fly
<b>onPrev</b> (function(opt)) - a callback shooten once PREV event is invoked. "opt" is the options of the actual gallery; useful to change parameters n the fly

h2. Metadata parameters:

All the parameters above can be replaced on each element as metadata (see: http://plugins.jquery.com/project/metadata)

h2. Methods:

<b>$.mbBgndGallery.changeGallery(el,array)</b> - with this you can change the gallery's images on the fly.
Ex.:
<pre><code>
var gallery=$("#wrapper #contentText").get(0);
var array=jQuery.loadFromSystem(folder);
$.mbBgndGallery.changeGallery(gallery,array);
</code></pre>
