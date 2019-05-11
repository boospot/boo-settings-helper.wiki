This helper class lets you create the settings page for your plugin using the Wordpress Settings API without having to deal with the API directly.
You follow the steps:
1. copy the class in plugin assets folder and require the class in your plugin files (add dependency)
2. hook into `admin_menu` and provide a callback function
3. Provide the array to build your sections and fields. Its that easy.

Simple Example:

```
add_action( 'admin_menu', 'admin_menu_using_boo_helper_simple' );
function admin_menu_using_boo_helper_simple() {

	require_once 'vendor/boo-settings-helper/class-boo-settings-helper.php';

	$config_array_plain = array(
		'tabs'     => true,
		'menu'     =>
			array(
				'page_title' => __( 'Plugin Name Settings', 'plugin-name' ),
				'menu_title' => __( 'Plugin Name', 'plugin-name' ),
				'capability' => 'manage_options',
				'slug'       => 'plugin-name',
				'icon'       => 'dashicons-performance',
				'position'   => 10,
				'parent'     => 'options-general.php',
				'submenu'    => true,
			),

		'sections' =>
			array(
				array(
					'id'    => 'general_section',
					'title' => __( 'General Settings', 'plugin-name' ),
					'desc'  => __( 'These are general settings for Plugin Name', 'plugin-name' ),
				),
				array(
					'id'    => 'advance_section',
					'title' => __( 'Advanced Settings', 'plugin-name' ),
					'desc'  => __( 'These are advance settings for Plugin Name', 'plugin-name' )
				)
			),
		'fields'   => array(
			'general_section' => array(
				array(
					'id'    => 'text_field_id',
					'label' => __( 'Text Field', 'plugin-name' ),
				),
				array(
					'id'    => 'color_field_id',
					'label' => __( 'Color Field', 'plugin-name' ),
					'type'  => 'color',
				),
				array(
					'id'      => 'radio_field_id',
					'label'   => __( 'Radio Button', 'plugin-name' ),
					'desc'    => __( 'A radio button', 'plugin-name' ),
					'type'    => 'radio',
					'options' => array(
						'radio_1' => 'Radio 1',
						'radio_2' => 'Radio 2',
						'radio_3' => 'Radio 3'
					),
					'default' => array(
						'radio_1' => 'radio_1',
						'radio_2' => 'radio_2'
					)
				),
				array(
					'id'      => 'select_field_id',
					'label'   => __( 'A Dropdown Select', 'plugin-name' ),
					'desc'    => __( 'Dropdown description', 'plugin-name' ),
					'type'    => 'select',
					'default' => 'option_2',
					'options' => array(
						'option_1' => 'Option 1',
						'option_2' => 'Option 2',
						'option_3' => 'Option 3'
					),
				),
			),
			'advance_section' => array(
				array(
					'id'                => 'adv_text_field_id',
					'label'             => __( 'Another Text', 'plugin-name' ),
					'desc'              => __( 'with sanitize callback "sanitize_title"', 'plugin-name' ),
					'placeholder'       => __( 'Text Input placeholder', 'plugin-name' ),
					'type'              => 'text',
					'default'           => '',
					'sanitize_callback' => 'sanitize_title'
				)
			)
		),
		'links'    => array(
			'plugin_basename' => plugin_basename( __FILE__ ),
			'action_links'    => true,
		),
	);

	$settings_helper = new Boo_Settings_Helper( $config_array_plain );

}
```

