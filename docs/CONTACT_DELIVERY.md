# Inquiry delivery

The public contact address is `info@cleantechltd.co.kr`.

The FormSubmit recipient is temporarily restored to `chongchon3@gmail.com`, the
previous recipient with confirmed historical deliveries. A visitor reported a
failed submission after the recipient was changed to the official mailbox, and
activation of that mailbox could not be confirmed. Do not treat HTTP 200 alone
as proof of acceptance: the API must also return `success: true` or `"true"`.

Before switching the form recipient to `info@cleantechltd.co.kr`, complete the
FormSubmit activation for that mailbox and the production website. Test form
behavior with intercepted requests; do not send test inquiries without explicit
authorization. Actual email delivery has not been verified in this repair.

Failed submissions retain all fields and offer a user-initiated email link to
the official address with the entered inquiry included. The link opens an email
draft; it does not send automatically.
