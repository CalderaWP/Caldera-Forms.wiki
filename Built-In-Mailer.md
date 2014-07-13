The built in mailer is the submission notification email.
By default this is enabled on new forms.

The mailer users the WordPress `wp_mail()` function. This allows the mailer to take advantage of WordPress email plugins like using SMTP for sending.

## Email Message
The Email Message field, by default, is blank.
You can use field tags `%field_slug%` can be used as place holders for submitted values.
### Email Message Conditionals
To enhance the email message, you can use field conditionals to alter the message depending on submission. This is used with `[if field_slug]` , `[else]` and `[/if]`. This allows you to have a message with just the fields that are filled in.
for example.
```
Name: %name%
Email: %email%
[if location]Location: %location%[/if]
```
This will not include the Location: line if the location field was not filled in.
You can also have specific value requirements for the if.
```
Name: %name%
Email: %email%
[if share_location="yes"] Location: %location% [/if]
```
This will only show the location in the email if the 'Share Location' was selected.

You can also add an `[else]` to indicate an alternate text if the condition is not met.
```
Name: %name%
Email: %email%
[if location] Location: %location% [else] No location entered [/if]
```

