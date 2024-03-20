Basically verbatim from [allauth docs](https://docs.allauth.org/en/latest/account/views.html), placed here to save time

Other Useful links for slightly more [granular account usage](https://docs.allauth.org/en/latest/account/index.html)


## Signup, Login, Logout

### Login page:
**URL name:** `account_login`

Login via the `allauth.account.views.LoginView` view at `/accounts/login/`

### Signup
**URL name:** `account_signup`

Sign up via the `allauth.account.views.SignupView` view at `/accounts/signup/`

### Logout
**URL name:** `account_logout`

Logout via the `allauth.account.views.LogoutView` view at `/accounts/logout/`
_Note_: logout requires confirmation, and by means of POST request for security reasons.

## Password Management

### Setting Password
**URL name:** `account_set_password`

Set pw via the `allauth.account.views.PasswordSetView` view at `/accounts/password/set/`

### Changing Password
**URL name:** `account_change_password`

Change pw via the `allauth.account.views.PasswordChangeView` view at `/accounts/password/change/`

_Note_: If user is signing up via socials (I think only google is permitted right now, if it works), they will not go through password setting.

### Resetting Password
**URL name:** `account_reset_password`

Reset pw via the `allauth.account.views.PasswordResetView` view at `/accounts/password/reset/`

_Note_: This will send an email with reset link that leads to `PasswordResetFromKeyView`

## Email Management

### General Management
**URL name:** `account_email`

Manage email addresses on account via the `allauth.account.views.EmailView` view at `/accounts/email/`

Here you can:
- add + verify email addresses
- remove addresses
- select primary address