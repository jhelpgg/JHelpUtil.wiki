# Dynamic class loading

## Introduction

Some time its use full to be able add code without have to compile and deploy all code.
Dynamically load code responds to this needs. You can easily add plug-ins or patches without need touch the hart of the system.

## [jhelp.util.classLoader.JHelpClassLoader](https://github.com/jhelpgg/JHelpUtil/blob/master/src/jhelp/util/classLoader/JHelpClassLoader.java)

Its a class loader that allow you to aggregate several class loaders and add some class file dynamically in the code.

## [jhelp.util.classLoader.JHelpJarClassLoader](https://github.com/jhelpgg/JHelpUtil/blob/master/src/jhelp/util/classLoader/JHelpJarClassLoader.java)

This class can load class stored in **JAR** files. Use full for do a plug-in system

## Example of a light plug-in system

First create interface that be shared between "hart" and all plug-ins jar

    package com.example.plugin;

    /**
     * Plug-ins main class
     */
    public interface Plugin
    {
        /**
         * Initialize the plugin
         */
        public void intializePlugin();
        /**
         * Plugin name
         * @return Plugin name
         */
        public String getPluginName();
    }

We also decide that in each plug-in jar their a text file that contains the complete name of class that implements this interface. The name of the file will be **plugin** in directory with same name as the jar.

In "hart" system , we load plug-in jar like that : 

    //...
    import jhelp.util.reflection.Reflector;
    //...
    
    // ...
    
    /**The plugin class loader*/
    private JHelpJarClassLoader pluginClassLoader;
    /**Available plug-ins*/
    private HashMap<String, Plugin> plugins;
    
    //....  
    
    /**
     * Load a plug-in jar
     * @param pluginPath Plug-in jar path
     */
    public void loadPlugin(String pluginPath)
    {    
        BufferedReader bufferedReader = null;
        
        try
        {
             this.pluginClassLoader.add(pluginPath);
             File file = new File(pluginPath);
             String pluginDescriptionPath=file.getName()+"/plugin";
             bufferedReader = new BufferedReader(new InputStreamReader(this.pluginClassLoader.getResourceAsStream(name));
             String className = bufferedReader.readLine();
             Plugin plugin = (Plugin)Reflector.newInstance(className, this.pluginClassLoader);
             String pluginName = plugin.getPluginName();
             plugin.intializePlugin();
             this.plugins.put(pluginName, plugin);
        }
        catch(Exception exception)
        {
            //TODO :  manage exception
        }
        finally
        {
            if(bufferedReader!=null)
            {
                try
                {
                    bufferedReader.close();
                }
                catch(Exception exception)
                {
                }
            }
        }
    }

    /**
     * List of plug-ins name
     * @return  List of plug-ins name
     */
    public Set<String> pluginsList()
    {
        return this.plugins.keySet();
    }

    /**
     * Obtain a plug-in
     * @param pluginName Plug-in name
     * @return The plug-in OR null if plug-in not exists
     */
    public Plugin getPlugin(String pluginName)
    {
        return this.plugins.get(pluginName);
    }

Now it plugin it-slef implements the interface **Plugin**, for example implementation named **com.example.plugin.MyPlugin**, the jar name name is **MyPlugin.jar**.
The hierarchy inside **MyPlugin.jar** : 

    MyPlugin.jar
        |-com
        |    |-example
        |         |-plugin
        |             |-MyPlugin.class
    ....
        |-MyPlugin.jar
        |    |-plugin
    ...

Inside plugin file : 

    com.example.plugin.MyPlugin

