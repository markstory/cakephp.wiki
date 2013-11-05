CSRF tokens are currently provided by the SecurityComponent, unfortunately it brings other annoying features along with it like form tampering prevention that often need to be disabled.

It would be ideal to have a standalone CSRF component. SecurityComponent could also enable the CSRF component so that people get the benefit of both.

* It should use Cookies for token instead of session. This makes storage, comparison and usage more efficient and  require fewer dependencies.
* It should integrate with FormHelper and automatically set the CSRF token to the view variables when enabled.