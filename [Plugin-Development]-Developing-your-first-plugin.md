If you have not already please see [Getting Started](https://github.com/flaminggenius/CSVAnalyzerPro/wiki/%5BPlugin-Development%5D-Getting-Started)

For source code of this example please visit [GDBGExample](https://github.com/flaminggenius/CSVAnalyzerPro/tree/master/CSV%20Analyzer%20Pro/CSV%20Analyzer%20Pro/Core/PluginSystem/GDBGExample)

We will be continuing with our plugin `BlackGridTheme`(Renamed BlackGridPlugin)

Our class currently looks like this

```c#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace BlackGridPlugin
{
    public class Class1
    {
    }
}
```

In order for us to target the plugin system we have to add `using CSV_Analyzer_Pro.Core.PluginSystem;` Which imports our `IPlugin` class. Now we can inherit from `IPlugin`

You code should now look like this

```c#
using CSV_Analyzer_Pro.Core.PluginSystem;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace BlackGridPlugin{
    public class Class1 : IPlugin{

    }
}
```
If you see errors thats normal cause we havent implemented any definitions yet

Since in this plugin we will be modifying the datagrid and our program uses `syncfusion` we will need to add a reference to the grid class of syncfusion

```c#
using CSV_Analyzer_Pro.Core.PluginSystem;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using Syncfusion.Windows.Forms.Grid;

namespace BlackThemePlugin{
    public class Class1 :IPlugin{
        
    }
}
```

Now we can begin add our definitions

```c#
using CSV_Analyzer_Pro.Core.PluginSystem;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using Syncfusion.Windows.Forms.Grid;

namespace BlackThemePlugin{
    public class Class1 : IPlugin{
        //Specify the name of the plugin
        public string Name {
            get {
                return "BlackGridTheme";
            }
        }
        
        //Specify the plugin version
        public string Version {
            get {
                return "0.0.1a";
            }
        }

        //Specify the build version the plugin is targetting
        //Older plugins may not work cleanly with new builds
        //Users will be warned if using an outdated plugin
        public string TargetVersion {
            get {
                return "0.0.3";
            }
        }

        //Describe what this plugin does
        public string Description {
            get {
                return "Black theme for the dataGrid";
            }
        }

        //Specify what framework you are targeting in the application
        //In this example were changing the theme of the grid
        //So we have to target that portion of the framework
        public string TargetFramework {
            get {
                return "GridDataBoundGrid";
            }
        }

        //Since we are targeting the GDBG we must implement this into our action
        //This is where we handle all nessceary code
        //You can also add calls to other functions within this function
        //However you must call all functions through this call
        //Or the application will never reconize the call
        void IPlugin.Action(GridDataBoundGrid dbg){
            //Change the theme of the grid
            dbg.GridVisualStyles = Syncfusion.Windows.Forms.GridVisualStyles.Office2010Black;
        }
    }
}
```

I went into detail commenting the code hopefully everything makes sense. You can now build the .dll file and put it in the plugin folder of your program to test its functionality

For a pre-built example of this please [Download it here](https://github.com/flaminggenius/CSVAnalyzerPro/tree/master/PluginDevResources/ExamplePlugins)

For more information please see the documentation on [`Syncfusion`'s `GridDataBoundGrid`](https://help.syncfusion.com/windowsforms/databoundgrid/getting-started)

This is a minimalistic example of what all you can theres much more you can do if you put your mind to it :)

Now your ready for [Whats Next](https://github.com/flaminggenius/CSVAnalyzerPro/wiki/Whats-Next)