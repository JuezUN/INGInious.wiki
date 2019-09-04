# How to create plugins

INGInious provides a simple plugin system that allow to register some hooks to extend existing features, create newfrontend pages and features, and add new authentication methods.

Hooks actually call callback functions that you indicated with the `add_hook` method from `HookManager`. Please note that all hooks may be called by another thread, so all actions done into a hook have to be thread-safe.

To see how to create a plugin and more information please refer to [creating plugins](https://inginious.readthedocs.io/en/v0.5/dev_doc/plugins.html) from the original documentation.