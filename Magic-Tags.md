Magic tags are values that are replaced with dynamic data like Date, user ID, ip address etc...

They look like: `{tag}` or `{type:value}`
Tags can be used in any field default or select option value/label as well as in the mailer message body, and subject.

I'll add in a nice selector but for now they need to be added manually. below is a list of available tags:

### Submitter details
- `{ip}` - IP address
- `{date:format_string}` eg. {date:Y-m-d H:i:s} or {date:r}
- `{embed_post:field}` eg. {embed_post:post_title} or {embed_post:post_guid}
- `{user:field}` eg. {user:user_login}, {user:user_email}, {user:id} etc..

### Variables
- `{post:name}` - gets the value of a POST variable 
- `{get:name}` - gets the value of a GET variable
- `{request:name}` - gets the value of a request variable

### Extending tags
You can add your own by using the `caldera_forms_do_magic_tag` filter. Tags must be in the `{tag}` format. The filter will be passed the trimmed version string. You'll need to explode the : manually if needed. This allows you greater freedom in adding your own types. So `{mytag:part}` will be passed as `my_tag:part` the returned value will be used to replace the tag.

You cannot redefine the above system tags.

