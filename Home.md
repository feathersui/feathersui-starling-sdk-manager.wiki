## Command Line Options

### `-config`

By default, the Feathers SDK Manager loads [this configuration file](https://feathersui.com/sdk/feathers-sdk-manager/sdk-manager-config-1.0.xml) from the Feathers website. The `-config` option may be used to load a custom configuration file from your hard drive, for testing purposes.

### `-cache`

Saves all downloaded files to a directory on your hard drive so that they don't need to be downloaded again when installing again later. When developing the Feathers SDK Manager, this saves on bandwidth if you are testing a feature that requires a full download of the SDK and all of its dependencies. End users should use the `-cache` option with caution. Adobe may update the AIR SDK with newer builds at the same URL. You may not get the latest version if you pull from the cache. A failed download may also require manually deleting items in the cache.