Form processors enable the form to "do stuff" when submitted.
To define a new processor simply register your processor via the get processors filter.

```php
add_filter('caldera_forms_get_form_processors', 'my_form_processor');

function my_form_processor($processors){
	$processors['my_processor_slug'] = array(
		"name"				=>	'My Form Processor',
		"description"		=>	'What my processor does',
		"icon" 				=>	plugin_dir_url( __FILE__ ) . 'my-icon.png',
		"pre_processor"		=>	'function_to_run_pre_process',
		"processor"			=>	'function_to_run_process',
		"post_processor"	=>	'function_to_run_post_process',
		"template"			=>	plugin_dir_path( __FILE__ ) . "config_template.php",
		"default"			=>	array(
			'config_option'		=>	"default_value",
			'another_option'	=>	"another_default_value",
		)
	);
	return $processors;
}
```
Not all options are required. The bear minimum are:
```php
	$processors['my_processor_slug'] = array(
		"name"				=>	'My Form Processor',
		"description"		=>	'What my processor does',
	);
```