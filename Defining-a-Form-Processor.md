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

![Form Processors list](http://cl.ly/image/1C1N0k3J1J0n/form-processors.png)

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
* conditionals [boolean : default true - false disabled conditionals (always use) ] 

##Processor Functions##
###pre_processor($config, $form)###
`$config` Is the array containing the processors configuration
`$form` is the full form structure

This function handles verification/validation of submission. It is not intended on doing anything other than checking all requirements are met.
To break the process return a break array:
```php
$break = array(
	'type'	 =>	'break type [error|success|info|warning]', // sets banner color/class
	'note'	 =>	'note to display to user',
	'fields'	 =>	array( // optional if fields have failed.
		'field_id'	=>	'fail reason'
	)
);
return $break;
```
The variable `$transdata` is globalized here for you to be able to read from and write to. This allows you to store data regarding the your process in the event you need break the process i.e a redirect.

###process($config, $form)###
`$config` Is the array containing the processors configuration
`$form` is the full form structure


This function is intended on doing something with the data after it has been validated.

Returning an array creates entry meta data which is displayed in a tab in the Entry Viewer:
![meta tab](http://cl.ly/image/0Z3n1q3A3e0T/meta-tab.png)

If you need to break a processes chain, it can only be done by setting an error in the globalized transdata:
```php
$transdata['error'] = 'Reason for breaking';
```
This is not a return, it's globalized and is checked after each process. Once set, no further processing takes place and the user is returned to the form to display the error.
This is ONLY for urgent errors as resubmitting will run previous processes again . The validation pre_process should check data first. (you can use the transdata to store process information to prevent reprocessing if needed).
```

###post_processor($config, $form)###
`$config` Is the array containing the processors configuration
`$form` is the full form structure

This function is intended for finishing off after complete success where resubmission cannot take place. Like sending notifications. This process cannot be broken out of.

As in the `process`, returning an array creates entry meta data which is displayed in a tab in the Entry Viewer.

The `$transdata` value, while still available and globalized, will be deleted after these have completed, so saving data to it is not necessary.