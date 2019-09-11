![CX](../../Images/blob/master/headers/cx.png?raw=true)
[**HOME**](./) » [**NATIVE PACKAGES**](./#native-packages) » **GLFW**

# Using glfw in CX
To use the glfw-Functions you first have to import it:
```go 
import "glfw" 
```
[Source Code](https://github.com/skycoin/cx/blob/develop/cx/op_glfw.go)

If you can't find any documentation on your problem have a look at the official [glfw.org-documentation](https://www.glfw.org/documentation.html)
## Table of Contents
* [glfw.CreateWindow](#glfwcreatewindow)
* glfw.GetCursorPos
* glfw.GetFramebufferSize
* glfw.GetTime
* glfw.GetKey
* glfw.GetKeyCallback
* glfw.GetWindowName
* glfw.GetWindowPos
* glfw.GetWindowSize
* glfw.Fullscreen
* [glfw.Init](#glfwinit)
* [glfw.MakeContextCurrent](#glfwmakecontextcurrent)
* glwf.PollEvents
* glfw.SetCursorPosCallback
* glfw.SetFramebufferSizeCallback
* glfw.SetInputMode
* glfw.SetKeyCallback
* glfw.SetMouseButtonCallback
* [glfw.SetShouldClose](#glfwsetshouldclose)
* glfw.SetWindowPos
* glfw.SetWindowPosCallback
* glfw.SetWindowSizeCallback
* [glfw.ShouldClose](#glfwshouldclose)
* glfw.SwapBuffers
* glfw.SwapInterval
* [glfw.WindowHint](#glfwwindowhint)

## Functions
### glfw.Init
Initializes the glfw-library
```go
glfw.Init()
```
```go
example -> see glfw.CreateWindow
```
### glfw.WindowHint
A function to save all setups for the next call of the function glfw.CreateWindow
```go
glfw.WindowHint(hint i32, value i32)
```
```go
example -> see glfw.CreateWindow
```
#### hints i32:

see the [glfw.org-documentation](https://www.glfw.org/docs/latest/window_guide.html#window_hints)

### glfw.CreateWindow
```go
glfw.CreateWindow(window_identifier str, window_width i32, window_height i32, window_caption str)
```
```go
//glfw.Init, glfw.WindowHint, glfw.CreateWindow (,glfw.MakeContextCurrent)
////inputs
var window_identifier str = "Window1"
var window_widht i32 = 1920  //pixles
var window_height i32 = 1000 //pixles
var window_caption str = "window-caption-example"
////function call
glfw.Init()
glfw.WindowHint(glfw.Resizable, glfw.False)
glfw.WindowHint(glfw.ContextVersionMajor, 2)
glfw.WindowHint(glfw.ContextVersionMinor, 1)

glfw.CreateWindow(window_identifier, window_width, window_height, window_caption)
glfw.MakeContextCurrent(window_identifier)
```
### glfw.MakeContextCurrent
Activates the given window
```go
glfw.MakeContextCurrent(window_identifier str)
```
```go
example -> see glfw.CreateWindow
```
### glfw.ShouldClose
Returns if the given window should be closed
```go
glfw.ShouldClose(window_identifier str)(should_close bool)
```
```go
//glfw.ShouldClose
////input
var window_identifier str = "Window1"
////output
var should_close bool
////function call
should_close = glfw.ShouldClose(window_identifier str)
for bool.not(should_close){
    //do something
}
////function call alternative
for bool.not(glfw.ShouldClose(window_identifier str)){
    //do something
}
```
### glfw.SetShouldClose
Sets the ShouldClose of the given window to the given bool value
```go
glfw.SetShouldClose(window_identifier str, should_close bool)
```
```go
//glfw.SetShouldClose
////input
var window_identifier str = "Window1"
var should_close bool = true
////function call
glfw.SetShouldClose(window_identifier, should_close)
```

## Constants -> add them to the functions where they are needed
* .False
* .True
* .Press
* .Release
* .Repeat
* .KeyUnknown
* .Cursor
* .StickyKeys
* .StickyMouseButtons
* .CursorNormal
* .CursorHidden
* .CursorDisabled
* .Resizable
* .ContextVersionMajor
* .ContextVersionMinor
* .Opengl.Coreprofile
* .Opengl.Profile
* .Opengl.ForwardCompatible
* .MouseButtonLast
* .MouseButtonLeft
* .MouseButtonRight
* .MouseButtonMiddle
