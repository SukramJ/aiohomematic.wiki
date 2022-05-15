### Q: I updated my Homematic device, but the integration still displays the old firmware version.

A: The firmware information is cached, like other static device information. To display the new firmware version the cache must be deleted and HA restarted. Use service [clear_cache](https://github.com/danielperna84/custom_homematic#homematicip_local).