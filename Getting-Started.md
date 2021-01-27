## Introduction
<p>For the sake of this getting started, things will be done in Gradle since that is what I am most comfortable with.
Though do bear in mind that I am still a student and ways here may not be the best way to accomplish what is happening. This guide is mainly for getting a project/game started and running with advanced topics such as UI and Render Effects being found elsewhere.</p>

## Gradle
First you should add this snippet to your build.gradle file to add the required repository and dependency to Sylk.
```gradle
repositories {
    jcenter()
}

dependencies {
    implementation "dev.penguinz:Sylk:VERSION"
}
```

Then I would recommend adding these custom tasks to your build.gradle to both Run the game and Distribute it into an executable jar.
```gradle
project.ext.mainClass = 'pain.to.main.class'

task run(type: JavaExec){
    group = "Custom"
    main = project.mainClass
    classpath = sourceSets.main.runtimeClasspath

}

task dist(type: Jar) {
    group = "Custom"
    duplicatesStrategy(DuplicatesStrategy.EXCLUDE)

    manifest {
        attributes 'Main-Class': project.mainClass
    }

    from (this.configurations.compileClasspath.collect { it.isDirectory() ? it.getName() : zipTree(it) })
    from (this.configurations.runtimeClasspath.collect { it.isDirectory() ? it : zipTree(it) })
    with jar
}
```
## Engine
<p>The entry point of the engine resides in the ApplicationBuilder class. There is a plethora of setter methods in the application builder to set things such as the title of the window, the window icon, if the window can be resized, etc.</p>

```java
public static void main(String[] args) {
     new ApplicationBuilder()
                .withLayers(new Game())
                .setTitle("Sylk Game")
                .setResizable(true)
                .setIcon("gameIcon.png")
                .buildAndRun();
}
```
<p>Next its important to know that the engine relies on a Layer based system of managing scenes. You will see below that a Layer can be created by implementing the Layer interface and creating the implementation of all the Layer methods.</p>

```java
public class Game implements Layer {
    
    @Override
    public void init() {
        
    }

    @Override
    public void update() {

    }

    @Override
    public void render() {

    }

    @Override
    public void onEvent(Event event) {

    }

    @Override
    public void dispose() {

    }
    
}
```
<p>And that should be all for making your window pop up and run. For functions such as Rendering and Input Management there will be pages for those soon.</p>