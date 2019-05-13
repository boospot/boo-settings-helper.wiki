Here is a Simple Example to show how it works:

**Note: This example assumes that you have the helper class in your plugin as per the following path:**
```
vendor/boo-settings-helper/class-boo-settings-helper.php
```

```
add_action( 'admin_menu', 'admin_menu_using_boo_helper_simple' );
function admin_menu_using_boo_helper_simple() {

	require_once 'vendor/boo-settings-helper/class-boo-settings-helper.php';

	$config_array_plain = array(
		'tabs'     => true,
		'menu'     =>
		