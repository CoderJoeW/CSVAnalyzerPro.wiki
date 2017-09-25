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

```