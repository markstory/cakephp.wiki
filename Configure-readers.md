Currently Configure can only read configuration files that define an array in PHP code.  It could be beneficial to remove this coupling and allow Configure to interact with a variety of configuration formats and storage options.  The current embedded coupling to files isn't flexible or extensible.

### Configure engines/readers

To borrow the engine term re-used across the framework, Configure could use engines or readers to read different configuration files.  Readers can be inserted into Configure and given an alias for use later.

	Configure::reader('default', new PhpConfigReader());
	Configure::reader('ini', new IniConfigReader());

By default CakePHP would attach a PhpConfigReader() instance at the top of `app/configs/bootstrap.php`.  Additional configuration readers could be attached as well. Calling `Configure::drop($reader);` would remove a reader alias from Configure.  You could also use `Configure::configured()` to get a list of readers currently loaded.  This provides an interface that is consistent with `Cache` and `CakeLog`.

### Loading configuration files

Configure can currently load runtime configuration from php files.  This feature would be easily extended with different readers/engines.  When reading a config file you could give the identifier and engine to read from.  

	// implied 'default' reader used.
	Configure::load('app_settings'); 
	
	// Read from the 'ini' reader.
	Configure::load('asset_compress', 'ini');
	
	// Read a config file from a plugin.
	Configure::load('Media.media');

Loading a configuration file would append/merge the loaded configuration into the Configure runtime object.  Readers would return an array representing the contents of the configuration identifier.

### Config reader interface

Configuration readers would have a simple interface.

	interface ConfigReaderInterface {
		function read($identifier);
	}

A reader's read() method would return the value of parsed configuration storage.  

### Core Readers

CakePHP would come with two built-in readers. `PhpConfigReader()` would be able to read the existing PHP configuration files.  These files would create a `$config` variable, or return an an array.  An `IniConfigReader` would also be provided, as reading ini config files, is already part of IniAcl.

### Storing runtime configuration

Currently `Configure` uses the `cache()` method to store runtime configuration.  Instead it could use the `Cache` class and store runtime configuration in a cache config of the user's choosing.

	Configure::store($name, $cacheConfig, $data = null);

`Configure::store` would optionally take an array of data to write. If null, all the contents of `Configure::$_values` would be stored.  Using Cache to store configuration, allows more performant storage solutions like APC or Memcached to be used for configuration.

### Loading stored runtime configuration

Stored runtime configuration, could be restored using `Configure::restore($name, $cacheConfig);`.  This would read data out of the Cache and merge it with the existing runtime configuration.