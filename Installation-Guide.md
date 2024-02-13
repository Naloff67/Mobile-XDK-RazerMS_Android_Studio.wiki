**Welcome to the Mobile-XDK-RazerMS_Android_Studio wiki!** 

## How to install !

1. first thing's first; Navigate to your Project Directory, edit your `build.gradle`(for Gradle projects) or `pom.xml`(for Maven projects): 



### For Gradle 

There are 2 files you need to add, below is an example of the files : 

- Sample : 
![image](https://github.com/Naloff67/Mobile-XDK-RazerMS_Android_Studio/assets/89504625/3efc0a62-bf27-4ef8-9f14-9d7bfd4961c3)

In your `build.gradle`(Project) add `maven { url 'https://jitpack.io' }` to `allprojects` method. 

```
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}

```

- Sample :

![image](https://github.com/Naloff67/Mobile-XDK-RazerMS_Android_Studio/assets/89504625/d913f868-2e43-497e-a04c-915c64af4bfa)

In your `build.gradle`(Module) add `implementation 'com.github.RazerMS:Mobile-XDK-RazerMS_Android_Library:<version>` to `dependencies` method.

replace `<version>` with the latest XDK version


``` 

dependencies {
    implementation 'com.github.RazerMS:Mobile-XDK-RazerMS_Android_Library:<version>'
}

```

- Sample : 

![image](https://github.com/Naloff67/Mobile-XDK-RazerMS_Android_Studio/assets/89504625/75db8180-a4e7-410b-bddd-52683a4df6dc)


### For Maven 

Add the following to your `pom.xml` file inside the `<dependencies>` section : 

```
<dependency>
	    <groupId>com.github.RazerMS</groupId>
	    <artifactId>Mobile-XDK-RazerMS_Android_Library</artifactId>
	    <version>Tag</version>
	</dependency>

```

- Sample : 



### The End

That's it! You've successfully added the `Mobile-XDK-RazerMS_Android_Studio` package to your Java project and can now leverage its features within your application !

Note : If you ever get lost you can use the example project provided in this git so you can follow along.

