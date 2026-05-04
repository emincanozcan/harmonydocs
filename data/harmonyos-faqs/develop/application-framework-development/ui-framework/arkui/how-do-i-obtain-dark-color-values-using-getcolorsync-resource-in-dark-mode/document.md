# How do I obtain dark color values using getColorSync(resource) in dark mode?

There are two methods:

1.  Pass the resource ID.
    
    this.getUIContext().getHostContext()?.resourceManager.getColorSync($r('app.color.xxx').id);
    
2.  Add configurations in the **module.json5** file of the package with a directory that includes the **dark** qualifier.
    
    "metadata": \[
      {
        "name": "ContextResourceConfigLoadFromParentTemp",
        "value": "true"
      }
    \],
