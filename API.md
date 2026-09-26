# Loading the API
## Maven
For maven, first add the Jitpack repository to your repositories if you haven't already:
```xml
<repository>
      <id>jitpack.io</id>
      <url>https://www.jitpack.io</url>
</repository>
```
And add the following in your dependencies:
```xml
<dependency>
      <groupId>com.github.MidenTheDev</groupId>
      <artifactId>ServerLevelsV3</artifactId>
      <version>LATEST-RELEASE</version>
      <scope>provided</scope>
</dependency>
```

## Gradle
For Gradle, you first have to add the Jitpack repository in your settings.gradle file at the end of your repositories:
```gradle
	dependencyResolutionManagement {
		repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
		repositories {
			mavenCentral()
			maven { url 'https://www.jitpack.io' }
		}
	}
```
Then add the following in your dependencies:
```gradle
dependencies {
	        compileOnly 'com.github.MidenTheDev:ServerLevelsV3:LATEST-RELEASE'
	}
```

# Events
## LevelUpEvent
## LevelDownEvent