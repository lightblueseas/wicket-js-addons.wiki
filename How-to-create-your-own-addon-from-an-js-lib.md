This is a step by step guide for create your own addon from an js. For our example we will implement an addon for the js library iscroll.js.

First we create a maven project with the name wicket-iscroll with the parent project wicket-js-addons:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" 
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  
  	<parent>
		<groupId>de.alpharogroup</groupId>
		<artifactId>wicket-js-addons</artifactId>
		<version>7.3.0</version>
		<relativePath></relativePath>
	</parent>
  
  <artifactId>wicket-iscroll</artifactId>
  
</project>
```

This extend all needed dependencies that you need for wicket and others.

As next step you have to create the JavaScriptResourceReference class for import the js and css files that are needed for iscroll.

```java
package de.alpharogroup.wicket.js.addon.iscroll;

import org.apache.wicket.request.resource.JavaScriptResourceReference;

/**
 * The Class {@link IscrollResourceReference} holds the references(js) for the js library iscroll.
 */
public class IscrollResourceReference extends JavaScriptResourceReference
{

	/** The Constant serialVersionUID. */
	private static final long serialVersionUID = 1L;

	/**
	 * Instantiates a new {@link IscrollResourceReference}.
	 */
	private IscrollResourceReference()
	{
		super(IscrollResourceReference.class, "iscroll.js");
	}

	/** The Constant INSTANCE. */
	private static final IscrollResourceReference INSTANCE = new IscrollResourceReference();

	/**
	 * Gets the singleton instance for this resource reference.
	 *
	 * @return the {@link IscrollResourceReference} instance
	 */
	public static IscrollResourceReference get()
	{
		return INSTANCE;
	}


}
```

In the same directory you have to put the iscroll.js