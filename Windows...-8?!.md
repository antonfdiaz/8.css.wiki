In this tutorial you will learn how to create windows! First, you can create a default window class like this:

`<div class="window default">`.

Or you could just put `<div class="window">` if you want to customize the window size and position.  
Then, inside of the window class, you can create the titlebar and the content, like this:  

```
<div class="title-bar">
    <span>Window Title</span>
    <button class="close">&#x2715;</button>
</div>
<div class="content">
    <h1>Window Content</h1>
</div>
```
### Full example

```
<div class="window default">
  <div class="title-bar">
      <span>Window Title</span>
      <button class="close">&#x2715;</button>
  </div>
  <div class="content">
      <h1>Window Content</h1>
      <p>This is where you write the content.</p>
  </div>
</div>
```

You can move the window by dragging it from the taskbar.