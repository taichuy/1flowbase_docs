# Build an Auth Plugin (GitHub OAuth)

The official [@taichuy/github-login](https://github.com/taichuy/1flowbase-official-plugins/tree/main/runtime-extensions/@taichuy/github-login) plugin demonstrates 1flowbase's managed authentication architecture: the plugin handles GitHub OAuth exchanges, user profile parsing, and account-age eligibility rules, while the Host owns encrypted secrets, browser-bound PKCE state, user records, session issuance, and audit transactions.

## Prerequisites

- 1flowbase Host **v0.5.8+** (with managed GitHub authentication support).
- A publicly reachable HTTPS origin (`API_AUTH_PUBLIC_ORIGIN`), e.g. `https://your-domain.example.com`.
- A GitHub OAuth App configured under **GitHub → Settings → Developer settings → OAuth Apps → New OAuth App**:

| GitHub OAuth Field | Example Value |
| --- | --- |
| Homepage URL | `https://your-domain.example.com` |
| Authorization callback URL | `https://your-domain.example.com/api/public/auth/external/callback` |

Configure `API_AUTH_PUBLIC_ORIGIN` on the backend and restart if modified:

```dotenv
API_AUTH_PUBLIC_ORIGIN=https://your-domain.example.com
```

Login requests only the minimal `user:email` scope (no `repo` scope). Store the **Client Secret** strictly in the Auth Center secret field—never in client code, URLs, or screenshots.

## 1. Install & Enable the Plugin

Open **Settings → Extensions**, install **GitHub**, and enable it. Installing makes the package available; enabling grants the authentication contribution its scoped HTTP egress and execution plan.

![GitHub login plugin in Extension Center](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/github-login/01-extension-center.png)

## 2. Create a GitHub Login Entry in Auth Center

Open **Settings → Auth Center** (`/settings/auth-center`), create a new entry, select **GitHub**, and fill in:

![Choose GitHub auth template](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/github-login/02-create-entry.png)

| Field | Value |
| --- | --- |
| Client ID | Your GitHub OAuth App Client ID |
| Client Secret | Your GitHub OAuth App Client Secret (write-only; leave blank when editing to preserve) |
| Callback URL | Read-only callback URL displayed by Host; must match GitHub OAuth App exactly |
| Allow New User Sign-ups | When enabled, eligible new GitHub identities register as regular members (disabled by default) |
| Minimum GitHub Account Age (Years) | Non-negative integer (`0` = no limit), checked on first registration in UTC calendar years |

![GitHub auth configuration form](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/github-login/03-configuration.png)

## 3. Link, Unlink & Recovery in Account Security

Users manage linked external logins under **Account → Security** (`/me/security`):
- **Password Tab**: Host-native password management remains independent and always accessible even if external auth plugins are disabled.
- **GitHub Tab**: Existing users can explicitly link their GitHub identity via OAuth. Email matches never auto-merge accounts—explicit linking while signed in is required.
- **Unlinking Protection**: Unlinking is only allowed when the account has at least one other usable login method (such as a local password). Historical bindings record an immutable numeric GitHub User ID so username or email changes never break ownership.

![Account security password tab](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/github-login/06-password-tab.png)

![Account security GitHub linking tab](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/github-login/04-link-account.png)

## 4. Sign In Flow & Registration Rules

Once enabled, **GitHub** appears on the 1flowbase sign-in screen and redirects straight to GitHub OAuth authorization.

![GitHub login option on sign-in page](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/github-login/05-sign-in.png)

| Scenario | Behavior |
| --- | --- |
| GitHub ID already linked | Signs into linked local account immediately (ignores sign-up toggle & account-age gate) |
| Previously unlinked GitHub ID | Rejected from creating a duplicate account; user must sign in via another method and click **Restore Link** |
| Never linked & sign-up disabled | Rejected with prompt to sign in and link an existing account |
| Never linked & sign-up enabled + age met | Provisions regular member using verified primary GitHub email |
| Account below minimum age or unverified email | Rejects first-time registration cleanly |

## Responsibility & Security Boundaries

- **Plugin owns**: OAuth authorize URL construction, code-to-token exchange, GitHub user/email lookup, and minimum-age check.
- **Host owns**: Client secret encryption, browser-bound OAuth `state` + PKCE, 10-minute one-time callback validation, atomic user provisioning/linking, last-login-method protection, session issuance, and audit logs.

Sources: [1flowbase Host repository](https://github.com/taichuy/1flowbase/tree/dev) · [Official @taichuy/github-login plugin](https://github.com/taichuy/1flowbase-official-plugins/tree/main/runtime-extensions/@taichuy/github-login)
