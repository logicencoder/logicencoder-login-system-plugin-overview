# Logic Encoder Login System

![Logic Encoder Login System sign-in page: Sign in and Create account tabs with email, password, Keep me signed in and Forgot password, next to the site's brand panel](assets/logicencoder-login-system-desktop.png)

Logic Encoder Login System is the WordPress plugin behind the member accounts of logicencoder.com. It gives the site its own pages for sign-in, registration, email verification and password reset, limits login attempts, blocks disposable email addresses, and decides which articles and downloads are for members only. The administrator gets a member list, editable email templates, an email log and a check of the sending domain's SPF, DKIM and DMARC records.

## Tech stack

| Layer | Technologies |
|---|---|
| Application | PHP, WordPress |
| Supporting technologies | HTML, CSS, JavaScript |

## A coherent member journey

The **Login & Access** settings decide where members land after signing in and whether marketing consent is required at registration, and set the password rules (minimum length and minimum numbers of letters, digits and special characters). Registration sends a verification email, a user can reach the account and contact pages afterwards, and the member list shows each account's role, registration date, country, verification state and consent.

## Recover access without a manual exchange

Forgot-password and reset flows let members recover access themselves. The emails come from a configurable sender (name, address and logo, with optional SMTP delivery) and the administrator edits six templates: welcome, password reset, email change notification, email verification, newsletter subscription and a test message, with a reference list of template variables.

## Control access to content

Each post or page can be set to block non-members completely or to show a preview: a real, server-side-truncated share of the content (between 5 and 90 percent, 30 by default) followed by a login prompt, like a newspaper paywall. A preview button shows the result before publishing. Downloads are managed as gated files that check access before they are served, and the `[member_downloads]` shortcode lists the downloads the current visitor may see.

## Manage users and communication

User administration lists members with ID, name, email, role, registration date, IP address, country, verified and consent columns. The security settings limit login attempts with a lockout duration, block disposable email addresses plus a custom domain list and can log logins. **Email logs** can be filtered by type, status and address, an email existence checker and an email cleanup tool help with problem accounts, and a deliverability panel shows the SPF, DKIM and DMARC records of the sending domain.

## Support and maintenance

The dashboard summarises the member base, quick actions run common maintenance, recent debug logs show what the plugin did, and a test-email tool confirms that messages leave the site.

---

Private code: [logicencoder-login-system-plugin](https://github.com/logicencoder/logicencoder-login-system-plugin)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
