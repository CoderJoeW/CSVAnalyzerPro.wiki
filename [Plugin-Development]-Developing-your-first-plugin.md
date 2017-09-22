If you have not already please see [Getting Started](https://github.com/flaminggenius/CSVAnalyzerPro/wiki/%5BPlugin-Development%5D-Getting-Started)

We will be continuing with our plugin `BlackGridTheme`

Our class currently looks like this

```c#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace BlackGridTheme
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

namespace BlackGridTheme{
    public class Class1 : IPlugin{

    }
}
```
If you see errors thats normal cause we havent implemented any definitions yet

