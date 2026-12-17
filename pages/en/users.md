# Users and security

1. [Managing administrators](#1-managing-administrators)
2. [Login and password](#2-login-and-password)
3. [Activity log and error list](#3-activity-log-and-error-list)
4. [Security notes](#4-security-notes)
5. [Privacy and external connections](#5-privacy-and-external-connections)

---

## 1. Managing administrators

Under **Administrator** in the menu you create additional users for the admin area. The **User management** tab contains:

- **Create new user:** user name, **password (at least 8 characters)** and e-mail address.
- **Existing users:** list with the time of the **last login**. Your own entry is marked **Me**.
- **Edit:** change user name and e-mail. You enter a **new password** twice. If the field stays empty, the password remains unchanged.
- **Delete:** after a confirmation prompt.

The e-mail address is needed for resetting the password. Therefore enter it for every user.

---

## 2. Login and password

You log in via `admin.php` with user name and password.

**Forgot your password?** On the login page, **Forgot password?** requests a link. You enter the stored e-mail address and receive a reset link that is valid for **4 hours**. For this, the server must be able to send e-mails.

**Changing the password:** Under **Settings** there is the **Change password** area with the current password and the new one twice.

**Login lockout:** After too many failed login attempts, LMOnext blocks the login for a few minutes. The message states the waiting time.

---

## 3. Activity log and error list

The **Log** tab shows the **activity log** with time, user, action, details and IP address. Among other things, the following is logged:

- Login and logout
- League deleted
- Backup created, restored or deleted
- User created, edited or deleted
- Settings changed
- `.l98` import

Below it is the **Errors/warnings** list with the latest PHP messages, newest first. It comes from the file `store/php_issues.log`. If you have problems, it is worth a look here before you look for help.

---

## 4. Security notes

- **SSL/HTTPS:** Under **Settings → Info**, LMOnext shows whether the site runs encrypted. Without SSL, passwords and session cookies are transmitted unencrypted. Activate a certificate with your host as soon as possible.
- **`install.php`** must be removed from the server after installation (see [Getting started](#getting-started)).
- **`store` folder:** Backups and logs are stored there. It should not be publicly accessible.
- Use a separate, long password for each administrator and create accounts only for people who really need them.

---

## 5. Privacy and external connections

This overview helps you write the privacy policy for your site. It does not replace legal advice. The operator of the site is responsible for the policy.

### Stored data

| What | Where | Content |
|---|---|---|
| **Administrator accounts** | Database | User name, e-mail address, password (stored only as a hash, not readable), time of the last login |
| **Activity log** | Database | Time, user, action, details and **IP address** (see [section 3](#3-activity-log-and-error-list)) |
| **Login lockout** | Database (table `login_attempts`) | Counts failed login attempts by IP address |
| **Error list** | `store/php_issues.log` | latest PHP messages |
| **Backups** | `store/` | complete copies of the database, including all of the data above |

Visitors without an account do not have to log in. Leagues, teams and results are sports data. Check for yourself whether names of players or teams (for example in player statistics or notes) contain personal data. The **Prediction game** addon additionally creates accounts for players, with real name and address depending on the setting. The **Player statistics** addon stores names and photos of players.

### Cookies

LMOnext sets **session cookies**. The admin area uses the cookie `lmonext_admin`, the visitor area the cookie `lmonext_frontend`. They are **HttpOnly** and **SameSite=Lax**, and additionally **Secure** when running over HTTPS. The cookie contains only the session ID. LMOnext also remembers the selected language there. The core does not set any advertising or tracking cookie.

### External connections

The core loads fonts and scripts from its own installation folder. In these cases the **server** (not the visitor) makes a connection to the outside:

| When | Target | Purpose |
|---|---|---|
| Opening the admin area, at most once per day | `www.liga-manager-online.org` | Checks whether a newer LMOnext version is available. The LMOnext version number is sent in the request's identifier (user agent) and, as with every request, the IP address of your server. |
| Addon manager: update check, installation from GitHub | `github.com`, `api.github.com` | Finds and downloads addons and checks for updates. If you use a GitHub token, it is sent along. |
| Translator: **Translate automatically** | `api.deepl.com` or `api-free.deepl.com` | The texts to be translated are sent to DeepL. This only happens when you trigger it. |

Other addons retrieve the websites described for them when you use them.
