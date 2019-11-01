<!-- # Contact Form -->

The Contact Form works through a combination of
[Google Forms](https://forms.google.com), [reCAPTCHA v2](https://developers.google.com/recaptcha/docs/display), Staticman, and [Instant Form Validation](https://www.sitepoint.com/instant-validation/).

**Note:** Staticman can only run reCAPTCHA v2 and no v3.

## Staticman + reCAPTCHA

Instructions from [GitHub - eduardoboucas: staticman-recaptcha](https://github.com/eduardoboucas/staticman-recaptcha/)

* Note: If the Staticman [encryption endpoint](https://api.staticman.net/v2/encrypt/) doesn't work, you can also use this [RSA Encryption/Decryption](https://www.devglan.com/online-tools/rsa-encryption-decryption) tool.


After [following the steps](https://staticman.net/docs) to install Staticman, you need to integrate reCAPTCHA.

1. [Sign up](https://www.google.com/recaptcha/admin) to reCAPTCHA. You'll be assigned a *Site key* and *Secret*.

2. Encrypt the secret using Staticman's encryption endpoint:

  ```
  https://api.staticman.net/v2/encrypt/YOUR-SECRET
  ```

3. Take the site key and the encrypted secret and add a reCAPTCHA block to your Staticman config file:

```yml
reCaptcha:
  enabled: true
  siteKey: "YOUR-SITE-KEY"
  secret: "YOUR-ENCRYPTED-SECRET"
```

4. Add the reCAPTCHA credentials to your form:

```html
<input type="hidden" name="options[reCaptcha][siteKey]" value="YOUR-SITE-KEY">
<input type="hidden" name="options[reCaptcha][secret]" value="YOUR-ENCRYPTED-SECRET">
```

5. Add the reCAPTCHA script and DOM element

```html
<div class="g-recaptcha" data-sitekey="YOUR-SITE-KEY"></div>
<script src='https://www.google.com/recaptcha/api.js'></script>
```

## Form Validation

Due to the importance of the Form Validation code, I've created a local copy at [_form-validation-tutorial](_form-validation-tutorial)

