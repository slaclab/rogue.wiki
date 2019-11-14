## Best Practices for Pyrogue Python Code

This is an attempt to capture best practice for coding style and organization when creating a pyrogue Device Tree.

### File naming
If a .py file only has one Device class, name it with an underscore. 
Example:
 > _DeviceClassName.py

It is preferred to organize all Device classes this way, to make them easier to find.

### Mapping to Firmware Modules
Try to write Device classes that map directly to firmware modules. This makes it easier to determine the relationship between the two. The Device class and firmware module should share the same name.

There may be cases when it makes sense to deviate from this rule. When this happens, be sure to document in the Python code which firmware modules are being mapped.
