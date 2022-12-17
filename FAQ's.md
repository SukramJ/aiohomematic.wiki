### What is the meaning of this persistant notification `HOMEMATICIP_LOCAL-XmlRPC-Server received no events`?
This integration does not fetch new updates from the CCU, it **receives** state changes and new values for devices from the CCU by the XmlRPC server.

Therefor the integration checks if this mechanism works:

Regardless of regular device updates, HA checks the availability of the CCU with a `PING` every 15 seconds, and expects a `PONG` event as a response on the XMLRPC server.
This persistent notification is only displayed in HA if the received PONG events and the device updates are missing for 5 minutes, but it also disappears again as soon as events are received again.

So the message means there is a problem in the communication from the CCU to HA that was **identified** by the integration but not **caused**.


### Name change in CCU not reflected in Home Assistant. Howto rename the device in HA.

* Option 1: Just rename entity_id and name in HA
* Option 2: Reload the Integration or restart HA, that will reload the names from CCU . This will show the the new entity name, if not changed manually in HA. The entity_id will not change.
* Option 3: Use the service `hahm.delete_device`. This deletes the device from all caches, and from entity/device_registry. A reload on the integration, or a restart of HA will recreate the device and entities. The new name will be reflected also in the entity_id.
* Option 4: Delete and reinstall the Integration. That will recreate all devices and entities with new names
 