# Reset Admin Password & Container Troubleshooting

This is an operations guide for administrators with PostgreSQL privileges. It handles identity recovery without relying on a full backup: **preserve the existing `root` user UUID while resetting only the account name, email, and password**.

```text
users.id unchanged
  -> business resource owners preserved
  -> audit log references preserved
  -> workspace memberships & role bindings preserved
```

Do not delete the `root` user and recreate it. That generates a new UUID and breaks ownership references tied to the previous `user_id`.

## Scope and Risks

- Database is PostgreSQL with current 1flowbase migrations applied.
- Target row is the unique user with `default_display_role = 'root'`.
- Existing browser sessions for this user will be invalidated.
- The new account and email must be globally unique; if they conflict with another local login identity, the transaction rolls back.

First stop the ingress containers so login requests are paused during the update (`db` and `plugin-runner` can stay running):

```bash
cd /srv/1flowbase/docker
docker compose stop api web
```

For external PostgreSQL deployments, replace each command with `docker compose -f docker-compose.external-db.yaml ...`.

Confirm the target UUID using built-in PostgreSQL:

```bash
docker compose exec db psql -U "${POSTGRES_USER:-postgres}" -d "${POSTGRES_DB:-1flowbase}" \
  -c "select id, account, email from users where default_display_role = 'root';"
```

The query must return **exactly one row**. If it returns zero or multiple rows, stop and inspect your database state first.

## Recommended: Transactional Node Script

`BOOTSTRAP_ROOT_PASSWORD` in `.env` is **plaintext** and must never be written directly to `users.password_hash`. 1flowbase uses Argon2id hashes; the script below computes the hash and updates both `users` and `user_auth_identities` atomically.

Install dependencies once on a trusted operations machine (Node 20+):

```bash
mkdir -p ~/1flowbase-ops && cd ~/1flowbase-ops
npm install pg argon2
```

Save as `reset-root-identity.mjs`:

```js
import { readFile } from 'node:fs/promises';
import { randomUUID } from 'node:crypto';
import process from 'node:process';
import argon2 from 'argon2';
import pg from 'pg';

const envFile = process.argv[2];
if (!envFile || !process.env.DATABASE_URL) {
  throw new Error('usage: DATABASE_URL=postgres://... node reset-root-identity.mjs /path/to/docker/.env');
}

const entries = (await readFile(envFile, 'utf8'))
  .split(/\r?\n/)
  .filter((line) => line && !line.startsWith('#') && line.includes('='))
  .map((line) => {
    const index = line.indexOf('=');
    return [line.slice(0, index), line.slice(index + 1)];
  });
const env = Object.fromEntries(entries);
const account = env.BOOTSTRAP_ROOT_ACCOUNT?.trim();
const email = env.BOOTSTRAP_ROOT_EMAIL?.trim();
const password = env.BOOTSTRAP_ROOT_PASSWORD;
if (!account || !email || !password) {
  throw new Error('docker/.env must contain BOOTSTRAP_ROOT_ACCOUNT, BOOTSTRAP_ROOT_EMAIL, and BOOTSTRAP_ROOT_PASSWORD');
}

const passwordLocalAuthenticatorId = '00000000-0000-0000-0000-000000000001';
const client = new pg.Client({ connectionString: process.env.DATABASE_URL });
await client.connect();
try {
  await client.query('begin');
  const roots = await client.query(
    "select id from users where default_display_role = 'root' for update",
  );
  if (roots.rowCount !== 1) {
    throw new Error(`expected exactly one root user, found ${roots.rowCount}`);
  }
  const userId = roots.rows[0].id;

  const conflict = await client.query(
    `select user_id from user_auth_identities
      where authenticator_id = $1
        and lower(subject_value) = any($2::text[])
        and user_id <> $3
      limit 1`,
    [passwordLocalAuthenticatorId, [account.toLowerCase(), email.toLowerCase()], userId],
  );
  if (conflict.rowCount) {
    throw new Error('the requested account or email already belongs to another local-login user');
  }

  const passwordHash = await argon2.hash(password, { type: argon2.argon2id });
  await client.query(
    `update users
        set account = $2, email = $3, password_hash = $4,
            session_version = session_version + 1,
            updated_by = $1, updated_at = now()
      where id = $1`,
    [userId, account, email, passwordHash],
  );
  await client.query(
    `delete from user_auth_identities
      where user_id = $1 and authenticator_id = $2
        and subject_type in ('account', 'email')`,
    [userId, passwordLocalAuthenticatorId],
  );
  for (const [subjectType, subjectValue] of [['account', account], ['email', email]]) {
    await client.query(
      `insert into user_auth_identities
          (id, user_id, authenticator_id, subject_type, subject_value, metadata, created_by, updated_by)
       values ($1, $2, $3, $4, $5, '{}'::jsonb, $2, $2)`,
      [randomUUID(), userId, passwordLocalAuthenticatorId, subjectType, subjectValue],
    );
  }
  await client.query('commit');
  console.log(`root identity reset for existing user ${userId}`);
} catch (error) {
  await client.query('rollback');
  throw error;
} finally {
  await client.end();
}
```

Set the target account, email, and password in `.env` (never pass secrets inline in shell history or source code), then run from a host that can reach PostgreSQL:

```bash
DATABASE_URL='postgres://flowbase:***@db.example.internal:5432/1flowbase?sslmode=require' \
  node ~/1flowbase-ops/reset-root-identity.mjs /srv/1flowbase/docker/.env
```

For built-in PostgreSQL, `DATABASE_URL` must point to the reachable host address, mapped port, and credentials defined in `docker/.env` (never use internal Docker hostname `db:5432` from a host Node process).

Restart the ingress containers once complete:

```bash
cd /srv/1flowbase/docker
docker compose up -d api web
```

Sign in with the new credentials to verify recovery. Both the previous password and previous browser sessions are invalidated.

## Emergency Manual SQL: Password Only

If account and email stay unchanged and you have already generated a compatible Argon2id hash securely, you may update `password_hash` directly. Never use PostgreSQL `MD5`, `crypt()`, or plaintext—they do not match 1flowbase password verification.

```sql
begin;

select id, account, email
from users
where default_display_role = 'root'
for update;

update users
set password_hash = '<pre-generated Argon2id hash>',
    session_version = session_version + 1,
    updated_at = now()
where id = '<root UUID confirmed above>';

commit;
```

Do not use this SQL snippet to change account or email; password login relies on `user_auth_identities` staying consistent with `users`. Use the transactional Node script above whenever changing account or email.

## Stop Conditions

Stop and roll back immediately rather than guessing if any of the following occur:

- The root query does not return exactly one row;
- The requested account or email is already taken by another user;
- Any connection error, transaction error, identity write failure, or post-reset login check fails;
- Multiple root accounts need changes or you are uncertain which UID is the target.
