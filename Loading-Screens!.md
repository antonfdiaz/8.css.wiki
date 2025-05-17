To add a loading screen to your website, you can add this HTML:

```
<div id="loading" class="segoe-ui">
  <h3>Loading the desktop</h3>
  <img src="path/to/loader.gif" height="80px">
  <p>Don't close your browser</p>
</div>
```

Make sure to replace the `src` with your loader path. Then, for animating it, write this JS code:

```
$(window).on("load",function() {
  $("#loading").fadeOut("slow");
});
```

Or if you want it to have a delay, write this code then:

```
$(window).on("load",function() {
  setTimeout(function() {
    $("#loading").fadeOut("slow");
  },3000);
});
```

And that's it for this tutorial! Bye!