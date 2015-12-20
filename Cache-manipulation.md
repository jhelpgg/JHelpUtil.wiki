# Cache manipulation

## Introduction

The main idea behind caches is to store some elements in RAM to access them quickly.
Caches automatic remove some elements with their intern rules.
To access a freed object, this one is create again, the mechanism is transparent, it's like if object still their.
Usually caches keeps in memory often used objects and freed others. The aim is to save time when access to popular objects. 
Freed objects are quick recycled by garbage collector.

## [jhelp.util.cache.Cache](https://github.com/jhelpgg/JHelpUtil/blob/master/src/jhelp/util/cache/Cache.java)

This cache let the **JVM** decides when its time to free memory. Usually it would prefer remove from memory long time not used objects first.

For use it, first create a class that extends [jhelp.util.cache.CacheElement](https://github.com/jhelpgg/JHelpUtil/blob/master/src/jhelp/util/cache/CacheElement.java). This class will describe how create the object. Then use [jhelp.util.cache.Cache](https://github.com/jhelpgg/JHelpUtil/blob/master/src/jhelp/util/cache/Cache.java) as hash map with the created class.

By example :

    package com.example;
    
    import java.io.IOException;
    import java.io.File;
    
    import jhelp.util.cache.CacheElement;
    import jhelp.util.gui.JHelpImage;
    
    /**
     * Cache element for create/recreate image each time its necessary
     */
    public class CacheElementImage extends CacheElement<JHelpImage>
    {
        /**Image path*/
        private String imagePath;
        
        /**
         * Create the cache element for image
         * @param imagePath Image path
         */
        public CacheElementImage(String imagePath)
        {
            this.imagePath = imagePath;
        }

        /**
         * Create the image from the path
         */
        @Override
        public JHelpImage createElement()
        {
            try
            {
                File file = new File(this.imagePath);
                return JHelpImage.loadImage(file);
            }
            catch(IOException exception)
            {
                return JHelpImage.DUMMY;
            }
        }
    }

Then somewhere in your code have : 

    //...
    private Cache<JHelpImage> imagesCache;
    
    // ...
        this.imagesCache = new Cache<JHelpImage>();
      
    //...
    /**
     * Obtain an image
     * @param imagePath Image path
     */
    public void getImage(String imagePath)
    {
        return this.imagesCache.get(imagePath, new CacheElementImage(imagePath));
    }

In getImage the **new CacheElementImage(imagePath)** is only used if the image not in cache or was freed.


## [jhelp.util.cache.CacheLimitedSize](https://github.com/jhelpgg/JHelpUtil/blob/master/src/jhelp/util/cache/CacheLimitedSize.java)

This cache is limit of number of elements. If the limit is reach one element is removed for add a new one. The rule of removed one depends on implementation of [jhelp.util.list.LimitedSizeHashMap](https://github.com/jhelpgg/JHelpUtil/blob/master/src/jhelp/util/list/LimitedSizeHashMap.java) you choose.

[jhelp.util.list.LimitedSizeHashMapFrequency](https://github.com/jhelpgg/JHelpUtil/blob/master/src/jhelptil/list/LimitedSizeHashMapFrequency.java) : It seeks the element least frequently used to remove this element.

[jhelp.util.list.LimitedSizeHashMapTime](https://github.com/jhelpgg/JHelpUtil/blob/master/src/jhelp/util/list/LimitedSizeHashMapTime.java) : It seeks the element the last time used is the oldest to remove this element.

## [jhelp.util.cache.CacheLimitedWeight](https://github.com/jhelpgg/JHelpUtil/blob/master/src/jhelp/util/cache/CacheLimitedWeight.java) 

Its a cache for [jhelp.util.list.HeavyObject](https://github.com/jhelpgg/JHelpUtil/blob/master/src/jhelp/util/list/HeavyObject.java) objects with a weight. Weight have the meaning you gave it. It can be for a file its number of bytes, by example. The cache have a limited maximum total weight it can carry, after that it makes room for accept other entries. The rule of removed one depends on implementation of [jhelp.util.list.LimitedWeightHashMap](https://github.com/jhelpgg/JHelpUtil/blob/master/src/jhelp/util/list/LimitedWeightHashMap.java) 

[jhelp.util.list.LimitedWeightHashMapFrequency](https://github.com/jhelpgg/JHelpUtil/blob/master/src/jhelp/util/list/LimitedWeightHashMapFrequency.java) : It seeks the element least frequently used to remove this element.

[jhelp.util.list.LimitedWeightHashMapTime](https://github.com/jhelpgg/JHelpUtil/blob/master/src/jhelp/util/list/LimitedWeightHashMapTime.java) : It seeks the element the last time used is the oldest to remove this element.

Its recommended to use [jhelp.util.list.HeavyObjectCreator](https://github.com/jhelpgg/JHelpUtil/blob/master/src/jhelp/util/list/HeavyObjectCreator.java) to really create object when its really need.

