I was wondering about a way to add shortcode functionality that would be in the spirit of the WordPress-Plugin-Boilerplate design.

I thought about adding a method in class **Plugin_Name** called **define_short_codes**.

	private function define_short_codes() {
		add_shortcode( "shorcodename", array($this->plugin_public,'shorcodenamefunctionname'));
	}

But as shown above, $plugin_public would have to be moved up to class scope instead of how it is currently implemented (shown below).

	private function define_public_hooks() {
		$plugin_public = new Plugin_Name_Public( $this->get_plugin_name(), $this->get_version() );
		$this->loader->add_action( 'wp_enqueue_scripts', $plugin_public, 'enqueue_styles' );
		$this->loader->add_action( 'wp_enqueue_scripts', $plugin_public, 'enqueue_scripts' );
	}

So I modified the constructor as follows:


	public function __construct() {
		$this->plugin_name = 'plugin-name';
		$this->version = '1.0.0';
		$this->load_dependencies();
		$this->set_locale();
		$this->plugin_admin = new Plugin_Name_Admin( $this->get_plugin_name(), $this->get_version() );
		$this->plugin_public = new Plugin_Name_Public( $this->get_plugin_name(), $this->get_version() );
		$this->define_admin_hooks();
		$this->define_public_hooks();
	}

And added the following at the class scope (and adjusted references to them elsewhere in code).

	var $plugin_admin;
	var $plugin_public;

