# In on-demand loading scenarios, is synchronous loading of dependent modules supported?

Yes. If module A depends on module B, then loading module A on demand will also synchronously load module B.
