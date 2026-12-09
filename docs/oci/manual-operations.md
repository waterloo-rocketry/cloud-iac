# OCI: manual operations

These operations are done in the OCI console or with the `oci` CLI, not in Terraform. The `.tf` files under [`oci/`](../../oci) describe everything Terraform manages; change those resources only through a PR (see [Applying changes](../applying-changes.md)).

## What is not managed by Terraform

No code records the resources below, so this list is their record. When you add, rename or remove one of them in the console, update this list in the same change.

Tenancy: `waterloorocketry`. Home region: `ca-toronto-1`. Object Storage namespace: `yzpwk4utrxdv`. Everything is in the root compartment.

### Terraform bootstrap

This repo does not provision these, including the Terraform state bucket. Terraform runs on them: if CI could change them, one bad apply could break every later apply or give CI more access.

| Resource | Name |
| --- | --- |
| State bucket (versioning on, private) | `waterloorocketry-terraform-state-ca-toronto-1` |
| CI users, in the Default identity domain | `waterloorocketry-terraform-ci-plan`, `waterloorocketry-terraform-ci-apply` |
| CI groups, in the Default identity domain | `terraform-ci-plan`, `terraform-ci-apply` |
| CI policy | `policy-waterloorocketry-terraform-ci-allow` |

The CI policy statements:

```text
Allow group 'Default'/'terraform-ci-plan' to read all-resources in tenancy
Allow group 'Default'/'terraform-ci-plan' to read objects in tenancy where target.bucket.name = 'waterloorocketry-terraform-state-ca-toronto-1'
Allow group 'Default'/'terraform-ci-apply' to read all-resources in tenancy
Allow group 'Default'/'terraform-ci-apply' to manage objects in tenancy where target.bucket.name = 'waterloorocketry-terraform-state-ca-toronto-1'
Allow group 'Default'/'terraform-ci-apply' to manage virtual-network-family in tenancy
Allow group 'Default'/'terraform-ci-apply' to manage instance-family in tenancy
Allow group 'Default'/'terraform-ci-apply' to manage buckets in tenancy
Allow group 'Default'/'terraform-ci-apply' to manage usage-budgets in tenancy
```

### Access roles

People get access through these groups and roles, all in the Default identity domain. Give each person the smallest one that covers their work. See [Add a team member](#add-a-team-member).

| Role | Kind | What it allows |
| --- | --- | --- |
| `Administrators` | Group, policy `Tenant Admin Policy` | Everything in the tenancy. Required to change the credit card or upgrade the account. Break-glass only. |
| Identity domain administrator | Identity domain admin role | Superuser of the Default domain: users, groups and roles, including adding anyone to `Administrators`. Treat as break-glass. |
| `infra-operators` | Group, policy `policy-waterloorocketry-operators` | Read everything, start, stop and reboot VMs, open serial consoles, view costs. Infrastructure changes still go through PRs. |
| `billing-managers` | Group, policy `policy-waterloorocketry-billing-managers` | Invoices, payment history, subscription details, Cost Analysis and billing support tickets. Budgets are read-only, because Terraform manages them. |

`policy-waterloorocketry-operators`:

```text
Allow group 'Default'/'infra-operators' to read all-resources in tenancy
Allow group 'Default'/'infra-operators' to use instances in tenancy
Allow group 'Default'/'infra-operators' to read usage-report in tenancy
Allow group 'Default'/'infra-operators' to manage instance-console-connection in tenancy
```

`read all-resources` also lets operators read every bucket, including the Terraform state. `use instances` also allows updates such as renaming a VM; the drift check reports those.

`policy-waterloorocketry-billing-managers`:

```text
Allow group 'Default'/'billing-managers' to manage accountmanagement-family in tenancy
Allow group 'Default'/'billing-managers' to manage invoices in tenancy
Allow group 'Default'/'billing-managers' to manage invoice-preferences in tenancy
Allow group 'Default'/'billing-managers' to read subscription in tenancy
Allow group 'Default'/'billing-managers' to read billing-schedules in tenancy
Allow group 'Default'/'billing-managers' to read subscribed-services in tenancy
Allow group 'Default'/'billing-managers' to read rate-cards in tenancy
Allow group 'Default'/'billing-managers' to read computed-usages in tenancy
Allow group 'Default'/'billing-managers' to manage usage-report in tenancy
Allow group 'Default'/'billing-managers' to read usage-budgets in tenancy
Allow group 'Default'/'billing-managers' to manage tickets in tenancy
```

Oracle's docs say that changing the credit card or upgrading the account requires the `Administrators` group, and no policy grants it. To let a billing manager do it, add them to `Administrators` for that change, then remove them. OCI rejects comma-separated resource types in one statement, so each resource type has its own line.

### Other manual resources

| Area | Resources | Why it stays manual |
| --- | --- | --- |
| Identity | The Default identity domain; its users; groups `Administrators` and `All Domain Users`; policy `Tenant Admin Policy` | A bad apply could lock every admin out. |
| Service policy | `console-iam-policy-20261124-2217`: `Allow service objectstorage-ca-toronto-1 to manage object-family in tenancy` | Lets Object Storage run lifecycle and replication work. Policies stay out of CI's reach. |
| Tags | Tag namespace `Oracle-Tags`, tag defaults `CreatedBy` and `CreatedOn` | Created with the tenancy. Terraform ignores `defined_tags` on every resource. |
| Billing | Payment method, account type, invoices, subscription | The OCI Terraform provider cannot manage them. |
| Inside the VMs | SSH keys, OS packages, services, data | Terraform ignores instance `metadata`. |
| Instance power state | Start, stop, reboot | Not set in the config, so it causes no drift. |
| Oracle-managed | `ManagedCompartmentForPaaS` and policy `PSM-root-policy-compartments`; OS Management Hub sources and profiles; identity domain system apps; the VCN DNS resolver, view and protected zones | Owned by Oracle services. Do not edit them. |

## Set up the OCI CLI

Console: [My profile](https://cloud.oracle.com/identity/domains/my-profile?region=ca-toronto-1)

1. Install it with [Oracle's install guide](https://docs.oracle.com/en-us/iaas/Content/API/SDKDocs/cliinstall.htm). On macOS: `brew install oci-cli`.
2. Configure it with an API key for your own user:

   ```sh
   oci setup config
   ```

   It asks for your user OCID (console: your profile icon > **My profile**), the tenancy OCID, and the region (`ca-toronto-1`), and it creates a key pair. Upload the public key it prints the path of: **My profile** > **API keys** > **Add API key** > **Paste a public key**.

   For a short session without a stored key, use `oci session authenticate --region ca-toronto-1` instead, and add `--auth security_token` to each command.
3. Check it works:

   ```sh
   oci os ns get   # prints the namespace, yzpwk4utrxdv
   ```

The CLI acts with your user's permissions. The user commands below need the identity domain administrator role.

## Add a team member

Console: [Identity domains](https://cloud.oracle.com/identity/domains?region=ca-toronto-1)

Set these once in your shell. `DOMAIN` is the Default identity domain's endpoint.

```sh
DOMAIN=https://idcs-55e465aae6374e20948501b4c3b3e663.identity.oraclecloud.com:443
EMAIL="<their email>"
```

1. **Create the user**, if they have no account yet. Console: **Identity & Security** > **Domains** > **Default** > **Users** > **Create user**, with their email as the username. CLI:

   ```sh
   oci identity-domains user create --endpoint "$DOMAIN" \
     --schemas '["urn:ietf:params:scim:schemas:core:2.0:User"]' \
     --user-name "$EMAIL" \
     --name '{"givenName":"<first name>","familyName":"<last name>"}' \
     --emails "[{\"value\":\"$EMAIL\",\"type\":\"work\",\"primary\":true}]"
   ```

   They get an activation email. If it does not arrive, use **Reset password** on their user page.

2. **Look up their user ID** (CLI only):

   ```sh
   USER_ID=$(oci identity-domains users list --endpoint "$DOMAIN" \
     --filter "userName eq \"$EMAIL\"" --query 'data.resources[0].id' --raw-output)
   ```

3. **Add them to the group for their role** (see [Access roles](#access-roles)). Console: **Domains** > **Default** > **Groups** > the group > **Add users**. CLI, with `GROUP` set to `infra-operators`, `billing-managers` or `Administrators`:

   ```sh
   GROUP=infra-operators
   GROUP_ID=$(oci identity-domains groups list --endpoint "$DOMAIN" \
     --filter "displayName eq \"$GROUP\"" --query 'data.resources[0].id' --raw-output)
   oci identity-domains group patch --endpoint "$DOMAIN" --group-id "$GROUP_ID" \
     --schemas '["urn:ietf:params:scim:api:messages:2.0:PatchOp"]' \
     --operations "[{\"op\":\"add\",\"path\":\"members\",\"value\":[{\"type\":\"User\",\"value\":\"$USER_ID\"}]}]"
   ```

   Membership takes effect at once; the policies are already in place.

4. **Break-glass admins only:** do both of these.
   - Add them to the `Administrators` group, as in step 3 with `GROUP=Administrators`. This gives full access to the tenancy's resources and billing.
   - Assign the identity domain administrator role. This lets them manage users, groups and roles. Console: **Domains** > **Default** > **Users** > the user > **Administrator roles** > **Identity domain administrator**. CLI:

     ```sh
     ROLE_ID=$(oci identity-domains app-roles list --endpoint "$DOMAIN" \
       --filter 'displayName eq "Identity Domain Administrator"' --query 'data.resources[0].id' --raw-output)
     oci identity-domains grant create --endpoint "$DOMAIN" \
       --schemas '["urn:ietf:params:scim:schemas:oracle:idcs:Grant"]' \
       --grant-mechanism ADMINISTRATOR_TO_USER --app '{"value":"IDCSAppId"}' \
       --grantee "{\"type\":\"User\",\"value\":\"$USER_ID\"}" \
       --entitlement "{\"attributeName\":\"appRoles\",\"attributeValue\":\"$ROLE_ID\"}"
     ```

5. Ask them to sign in and set up MFA.
6. Ask them to check one thing their role allows. For example, an operator stops and starts a VM; a billing manager opens **Invoices** and **Cost Analysis**.

To see who holds a role: **Domains** > **Default** > **Groups** > the group > **Users**, or **Domains** > **Default** > **Admin roles** > **Identity domain administrator** > **Manage users**. Do not list role holders in this repo; it is public.

### Remove a team member

With `DOMAIN`, `EMAIL` and `USER_ID` set as above:

1. **Remove them from each group.** Console: the group > **Users** > the user > **Remove**. CLI, once per group:

   ```sh
   GROUP_ID=$(oci identity-domains groups list --endpoint "$DOMAIN" \
     --filter "displayName eq \"$GROUP\"" --query 'data.resources[0].id' --raw-output)
   oci identity-domains group patch --endpoint "$DOMAIN" --group-id "$GROUP_ID" \
     --schemas '["urn:ietf:params:scim:api:messages:2.0:PatchOp"]' \
     --operations "[{\"op\":\"remove\",\"path\":\"members[value eq \\\"$USER_ID\\\"]\"}]"
   ```

2. **Remove the identity domain administrator role**, if they have it. Console: the user > **Administrator roles**. CLI, with `ROLE_ID` set as in step 4 above:

   ```sh
   GRANT_ID=$(oci identity-domains grants list --endpoint "$DOMAIN" \
     --filter "grantee.value eq \"$USER_ID\" and entitlement.attributeValue eq \"$ROLE_ID\"" \
     --query 'data.resources[0].id' --raw-output)
   oci identity-domains grant delete --endpoint "$DOMAIN" --grant-id "$GRANT_ID" --force
   ```

3. **Deactivate the user.** Console: the user > **Deactivate**. CLI:

   ```sh
   oci identity-domains user patch --endpoint "$DOMAIN" --user-id "$USER_ID" \
     --schemas '["urn:ietf:params:scim:api:messages:2.0:PatchOp"]' \
     --operations '[{"op":"replace","path":"active","value":false}]'
   ```

4. If they had a CI key, [rotate it](#rotate-a-ci-api-key).

Keep at least two break-glass admins. Do not remove the last member of `Administrators`.

## Rotate a CI API key

Console: [Identity domains](https://cloud.oracle.com/identity/domains?region=ca-toronto-1)

Rotate a CI user's key when it may have leaked, or when someone who had it leaves the team. A user can have at most 3 API keys, so the old and new keys can overlap.

1. Generate a key pair on your machine:

   ```sh
   openssl genrsa -out ci-key.pem 2048
   openssl rsa -in ci-key.pem -pubout -out ci-key-public.pem
   ```

2. Add the public key to the user. Console: **Identity & Security** > **Domains** > the user's domain > **Users** > the user > **API keys** > **Add API key** > **Paste a public key**. Or with the CLI:

   ```sh
   oci iam user api-key upload --user-id <user OCID> --key-file ci-key-public.pem
   ```

   Note the fingerprint it shows.

3. Update the GitHub environment for that user (`oci-plan` for the plan user, `oci-apply` for the apply user): set the secret `OCI_PRIVATE_KEY` to the contents of `ci-key.pem`, and the variable `OCI_FINGERPRINT` to the new fingerprint.

   ```sh
   gh secret set OCI_PRIVATE_KEY --env oci-plan < ci-key.pem
   gh variable set OCI_FINGERPRINT --env oci-plan --body "<new fingerprint>"
   ```

4. Check that the key works: for the plan user, re-run the latest `oci-terraform` workflow run, or start the `oci-drift` workflow. For the apply user, the next apply is the check.
5. Delete the old key from the user's **API keys** list.
6. Delete `ci-key.pem` and `ci-key-public.pem` from your machine.

## Give CI access to a new kind of resource

Console: [Policies](https://cloud.oracle.com/identity/domains/policies?region=ca-toronto-1)

The apply user can only manage the resource types in the [CI policy statements](#terraform-bootstrap). Before merging a PR that adds a resource type they do not cover (for example a load balancer or a vault), add a statement for the apply group, and add it to that list:

```text
Allow group 'Default'/'terraform-ci-apply' to manage load-balancers in tenancy
```

Console: **Identity & Security** > **Policies** > `policy-waterloorocketry-terraform-ci-allow` > **Edit policy statements**. The [policy reference](https://docs.oracle.com/en-us/iaas/Content/Identity/Reference/policyreference.htm) lists the resource-type names. If you skip this step, the apply fails with `404 NotAuthorizedOrNotFound`.

Keep the plan group's statements read-only, because any branch can use its key. CI plans skip the state lock, so the plan group does not need to write to the state bucket. `read all-resources` also lets it read objects in every other bucket, so do not keep secrets in buckets.

Never give either CI group `manage policies`, `manage groups`, `manage users` or `manage all-resources`. With any of these, CI could grant itself full control of the tenancy.

## State bucket

- Keep **Object Versioning** on. It is how an earlier state is restored (see [troubleshooting](troubleshooting.md#restore-an-earlier-state)).
- Keep it private, and do not create pre-authenticated requests. State contains every resource attribute.
- Never delete the bucket or its state objects. Lock objects end in `.lock`. Remove a stale lock with `terraform force-unlock`, not by deleting the object.
- If the bucket is ever recreated under a new name, update `backend.tf` in every stack and the `target.bucket.name` conditions in the CI policy.

## Instances

Console: [Instances](https://cloud.oracle.com/compute/instances?region=ca-toronto-1)

- **Start, stop or reboot:** **Compute** > **Instances** > the instance > **Start**, **Stop** or **Reboot**. This causes no drift.
- **SSH keys:** change them on the host, in `~/.ssh/authorized_keys`. Terraform ignores instance metadata. A metadata change made through Terraform could recreate the instance.
- **Resize** (OCPUs, memory) or **rename:** use a PR. The plan should show an in-place update.
- **Boot volume backups:** create one before risky work: **Storage** > **Boot volumes** > the volume > **Create boot volume backup**. Backups count toward the Always Free limits.
- **Idle reclamation:** Oracle may reclaim an idle Always Free instance (see the Always Free page below for the rule). If it is stopped, start it again; this causes no drift. If it is deleted, the drift check shows `+ create`. Do not just apply that plan, which creates a new instance from the image without its data. Decide first whether to restore from a backup or rebuild.
- **`Out of host capacity`** when creating an A1 instance: a temporary shortage of Always Free capacity. Try again later.

## Stay in the Always Free tier

Console: [Cost Analysis](https://cloud.oracle.com/account-management/cost-analysis?region=ca-toronto-1)

Keep every resource within Oracle's [Always Free resources](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm). The limits apply to the whole tenancy, so add up all existing resources, not only the ones in your PR.

- Before adding or resizing a resource, check its shape and size against that page. Compute, block volume (boot volumes included) and Object Storage are the limits most easily passed.
- Check **Billing & Cost Management** > **Cost Analysis** each month. Spend should be $0.00.
- The budget and its alert rules are in Terraform. Change them with a PR.

## Billing and account

Done only in the console, under **Billing & Cost Management**: payment method, account upgrade, invoices and subscription details.
