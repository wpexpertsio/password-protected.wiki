## 1.3
* Add option to allow administrators to use the site without logging in.
* Use DONOTCACHEPAGE to try to prevent some caching issues.
* Updated login screen styling for WordPress 3.5 compatibility.
* Options are now on the 'Reading' settings page in WordPress 3.5
* Added a contextual help tab for WordPress 3.3+.

## 1.3
* Added checkbox to allow access to feeds when protection is enabled.
* Prepare for WordPress 3.5 Settings API changes.
* Added 'password_protected_before_login_form' and 'password_protected_after_login_form' actions.
* Added 'password_protected_process_login' filter to make it possible to extend login functionality.
* Now possible to use 'pre_update_option_password_protected_password' filter to use password before it is encrypted and saved.
* Ready for [translations](http://codex.wordpress.org/I18n_for_WordPress_Developers).

## 1.2.2
* Escape 'redirect_to' attribute. Props A. Alagha.
* Show login error messages.

## 1.2.1
* Only disable feeds when protection is active.
* Added a "How to log out?" FAQ.

## 1.2
* Use cookies instead of sessions.

## 1.1
* Encrypt passwords in database.

## 1.0
* First Release. If you spot any bugs or issues please [log them here](https://github.com/benhuson/password-protected/issues).