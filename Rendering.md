## Introduction
<p>The basis of rendering is done similarly for all components that can be rendered such as objects, particles, and UI. All rendering should be done in the render method of any layer and is commonly done by starting the renderer, drawing objects to it, and finishing the renderer. Renderers in Sylk are capable of rendering to any of the available render layers. There are 4 main rendering layers and 2 UI layers that are able to be drawn to. And importantly, make sure not to initialize a renderer before the application has been started, this is why you should initialize renderers in the layer initialize method.</p>

## Main Renderer
<p>The main renderer is what is used to render most objects to the scene and has capabilities for lighting. Though to be able to render to the scene, we need to also create a camera that is used to define the viewport of what's being rendered.</p>

```java
private OrthographicCamera camera;
private MainRenderer renderer;

@Override
public void init() {
    this.camera = new OrthographicCamera();
    this.renderer = new MainRenderer();
}
```
Then on the layers update method, you should be updating the Camera to make sure its viewport is correct relative to its position and zoom.
```java
@Override
public void update() {
    camera.update();
}
```
Then finally in the render method of our layer, we need to start our renderer, draw to it, and then end it. Though to actually render something we need an object to render and a material to apply to it.
```java
@Override
public void render() {
    Light light = new AmbientLight(Color.white, 1);

    this.renderer.begin(camera);
    this.renderer.addLight(light);
    this.renderer.render(VAO.quad, new Transform(), new Material(new Color(1, 1, 0)));
    this.renderer.finish();
}
```
In the above example there is a lot happening in just a small amount of code so lets break it down. 
### Lighting
First we initialize our light for our scene as any objects rendered will not be visible unless there is some light acting upon it. In this case we are using an ambient white light with an intensity of 1, meaning our rendered object will be perceived as if there was no lighting it and game and everything would be showing its true values. There are other types of lights such as a point light which has a position and intensity, and a directional light which has the characteristics of a point light but also has a certain direction and angle it will shine in, similar to a flash light in real life.
### Models
Since we are working in 2D, there are only two possible shapes you can render in for now, a rectangle/quad and a triangle. You can access these basic shapes through the VAO class and provide them in the render method of the renderer.
### Transforms
For our positioning, scaling, and rotation of our elements, we use Transforms to provide those values to our renderer. Everything in Sylk works in a unit system in the world and is not based on screen pixel size, meaning elements will render the same and be responsive if you shrink or expand the game window. Do bear in mind that rotations in transforms work based off of radians and not degrees.
### Materials
Materials are the way we provide texture and color to our elements we render. A Material will always have a color and may or may not have a texture. In the above example we are providing a Color to our material of yellow(red and green mixed). Finally if you want to provide a texture to a material, you will first need to load it which is covered in the Asset Loading guide, then you need to provide a RefContainer which has a Texture type.
## Conclusion
In the end, rendering is a vital part to any game created with Sylk and can be utilized with other features such as particles and UI elements to make a fuller looking game. You can also check out the Post Processing Effects guide to apply different effects to your render layers.