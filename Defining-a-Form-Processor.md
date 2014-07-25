Form processors enable the form to "do stuff" when submitted.
To define a new processor simply register your processor via the get processors filter.

```php
add_filter('caldera_forms_get_form_processors', 'my_form_processor');

function my_form_processor($processors){
	$processors['my_processor_slug'] = array(
		"name"				=>	'My Form Processor',
		"description"		=>	'What my processor does',
		"icon" 				=>	plugin_dir_url( __FILE__ ) . 'my-icon.png',
		"author"			=>	'David Cramer',
		"author_url"		=>	'http://digilab.co.za',
		"template"			=>	plugin_dir_path( __FILE__ ) . "config_template.php",
		"default"			=>	array(
			'config_option'		=>	"default_value",
			'another_option'	=>	"another_default_value",
		),
		"pre_processor"		=>	'function_to_run_pre_process',
		"processor"			=>	'function_to_run_process',
		"post_processor"	=>	'function_to_run_post_process',
		"magic_tags"		=>	array(
			'returned_meta_value',
			'another_value',
			'type_based_value'	=>	array(
				'text',
				'email'
			)
		),
		"meta_template"		=>	plugin_dir_path( __FILE__ ) . "meta_template.php"
	);
	return $processors;
}
```
Only the `name` is required. A bear minimium example:
```php
	$processors['my_processor_slug'] = array(
		"name"				=>	'My Form Processor'
	);
```
This example will however give no config options to the user and wont run a process since there are no processor functions at all. You can hook in though and run them manually if needed.

##Processor Config Options##
* name [string]
* description [string]
* icon [string:url to 64x64 icon file]
* author [string authors name]
* author_url [string:url to authors website]
* template [string:path to handlebars config template]
* default [array key=>value of default config options]
* pre_processor [string|array function to run process]
* processor [string|array function to run process]
* post_processor [string|array function to run process]
* magic_tags [array of returned values from processor (process & post_process only)]
* meta_template [string:path to handlebars template for displaying process meta data (magic_tags) ]

##Processor Functions##
###pre_processor($config, $form)###
This function handles verification/validation of submission. It is not intended on doing anything other than checking all requirements are met.