## What we are going to do:
In this get started document, We are going to clone this repo in your plugin and then use necessary action hooks and code to create plugin settings menu page.
We are going to use "Plugin Name" as an example for this demonstration. This plugin directory name is also `plugin-name` 


## Steps

1. [Add the settings helper class to plugin files](#1-add-the-settings-helper-class-to-plugin-files)
2. [Hook into `admin_menu`](#2-hook-into-admin_menu)
3. [Require settings helper class in callback](#3-require-settings-helper-class-in-callback)
4. [Create Config Array and add Menu](#4-create-config-array-and-add-menu)
5. [Add Sections to config array](#5-add-sections-to-config-array)
6. [Add Fields to Sections](#6-add-fields-to-sections)
7. [Pass Config Array to Class Constructor](#7-pass-config-array-to-class-constructor)
8. [Final Callback Function Code](#8-final-callback-function-code)

### 1. Add the settings helper class to plugin files

We are in the main plugin directory `plugin-name`.

Create a folder named `vendor` in your main plugin directory.

now go inside the vendor directory and clone the repo in this vendor directory using the commands:

```
cd vendor
git clone https://github.com/boospot/boo-settings-helper.git
``` 

### 2. Hook into `admin_menu`

To Make things simple, we are going to add the code in main plugin file. You may ad this code in the file that is responsible for admin related functionality.

```
add_action( 'admin_menu', 'admin_menu_using_boo_setting_helper_simple' );
```

This callback method `admin_menu_using_boo_setting_helper_simple` shall be used to 

### 3. Require settings helper class in callback

Next we create the callback method and require the helper class in the function
```
function admin_menu_using_boo_setting_helper_simple() {

	// Require Settings Helper Class
	require_once 'vendor/boo-settings-helper/class-boo-settings-helper.php';

	// Create Config Array
	$config_array             = array();


	// Pass Config Array to Class Constructor
	$settings_helper = new Boo_Settings_Helper( $config_array );

}
```

### 4. Create Config Array and add Menu

Next step is to create config array in the method. Details about all options of config array can be found on the dedicated Wiki page, here we shall add simple config array:
```
// Create Config Array
$config_array             = array();
$config_array['menu']     = array(
    'page_title' => __( 'My Plugin Settings Page', 'plugin-name' ),
    'menu_title' => __( 'My Plugin Menu', 'plugin-name' ),
    'submenu'    => true,
    'parent'     => 'options-general.php',
);

```

This Config array adds the sub menu under WordPress Settings admin menu.

### 5. Add Sections to config array
Next step is to add section to the settings page. These sections can also serve as tabs.

Lets add 2 sections to the settings page:
1. General Section
2. Advanced Section

To achieve this, simply add an array element to `$config_array` with array key of `sections`. We can add as many sections as we want by simple adding more elements to sections array.

```
$config_array['sections'] = array(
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
);
``` 
### 6. Add Fields to Sections
Now we need to add fields to these sections. 
fields are added by adding a new array element with `array key` as `fields`.

This `fields` array is a multidimensional array with each element as fields of a specific section which is identified by array_key. so, `array_key = section_id`

As an example, we are going to add four fields (text, color, radio, select) to General section and one field to advanced section.

To do this, we need ot add an array element with id `fields` to the config array like this:

```
$config_array['fields']   = array(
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
            'default' => 'radio_2'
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
);
```

### 7. Pass Config Array to Class Constructor

Next step is to pass this config array to our Settings helper class Constructor:

```
// Pass Config Array to Class Constructor
$settings_helper = new Boo_Settings_Helper( $config_array );
```

### 8. Final Callback Function Code
After completing all the above steps, we shall be able to view the plugin settings page in wordpess admin.
 
Final code for `admin_menu` callback function will be looking like this:

```
function plugin_menu_using_boo_setting_helper_simple() {

	// Require Settings Helper Class
	require_once 'vendor/boo-settings-helper/class-boo-settings-helper.php';

	// Create Config Array
	$config_array             = array();
	$config_array['menu']     = array(
		'page_title' => __( 'My Plugin Settings Page', 'plugin-name' ),
		'menu_title' => __( 'My Plugin Menu', 'plugin-name' ),
		'submenu'    => true,
		'parent'     => 'options-general.php',
	);
	$config_array['sections'] = array(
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
	);
	$config_array['fields']   = array(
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
				'default' => 'radio_2'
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
	);

	// Pass Config Array to Class Constructor
	$settings_helper = new Boo_Settings_Helper( $config_array );

}

add_action( 'admin_menu', 'plugin_menu_using_boo_setting_helper_simple' );

``` 