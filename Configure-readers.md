Currently Configure can only read configuration files that define an array in PHP code.  It could be beneficial to remove this coupling and allow Configure to interact with a variety of configuration formats and storage options.  The current embedded coupling to files isn't flexible or extensible.

### Configure engines/readers

To borrow the engine term re-used across the framework, Configure could use engines or readers to read different configuration files.  Readers can be inserted into Configure and given an alias for use later.

	Configure::reader('default', new PhpConfigReader());
	Configure::reader('ini', new IniConfigReader());

By default CakePHP would attach a PhpConfigReader() instance at the top of `app/configs/bootstrap.php`.  Additional configuration readers could be attached as well.

### Loading configuration files

Configure can currently load runtime configuration from php files.  This feature would be easily extended with different readers/engines.  When reading a config file you could give the identifier and engine to read from.  

	// implied 'default' reader used.
	Configure::load('app_settings'); 
	
	// Read from the 'ini' reader.
	Configure::load('asset_compress', 'ini');
	
	// Read a config file from a plugin.
	Configure::load('Media.media');

Loading a configuration file would append/merge the loaded configuration into the Configure runtime object.