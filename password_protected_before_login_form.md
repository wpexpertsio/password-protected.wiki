Use this action to insert content above the login form.

### Example

```
function my_password_protected_before_login_form() {
	echo '<p>Your content here.</p>';
}
add_action( 'password_protected_before_login_form', 'my_password_protected_before_login_form' );
```