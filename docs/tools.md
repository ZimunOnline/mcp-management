# Tools

25 tools. `*` marks a required argument. The server's own `tools/list` is authoritative.

An argument the tool does not declare is refused, and so is a missing required one (400, the message names it).

A successful call returns `{"tool": name, "data": …}` as `structuredContent` and as JSON text. List tools put `items` and `next_page_token` inside `data`; `page_size` defaults to 50.

**Prices:** catalogue prices and online payment are not generally available yet. Leave the `price_*`, `billable_online`, `kind` and `immobilieneinheit_id` arguments alone.

## Organization

### `manage_get_organization`

Scope `manage:organization:read`. Get organization profile for the authorized organization.

### `manage_update_organization`

Scope `manage:organization:write`. Update organization profile fields.

Arguments: `name` string, `description` string, `timezone` string, `locale` string, `address` object

`timezone` is an IANA name such as `Europe/Berlin`.

## Team

### `manage_list_team_members`

Scope `manage:team:read`. List team members for the authorized organization.

Arguments: `page_size` integer, `page_token` string

### `manage_create_team_member`

Scope `manage:team:write`. Create a team member.

Arguments: `name`\* string, `email` string, `bio` string, `assigned_service` array, `working_days` array, `role` string, `active` boolean, `location_id` string

Leave `location_id` out on create and the only active location is filled in; with several, the member cannot be booked until one is set. The same applies to services and resources.

The `owner` role cannot be assigned, and only the owner can hand out a role other than `member`. Copy the shape of `working_days` from `manage_list_team_members`.

### `manage_update_team_member`

Scope `manage:team:write`. Update a team member.

Arguments: `member_id`\* string, `name` string, `email` string, `bio` string, `assigned_service` array, `working_days` array, `role` string, `active` boolean, `location_id` string

Send only the fields to change. The role rules of `manage_create_team_member` apply.

An email change is refused when the member is linked to a sign-in account (change it on the settings screen), or when another account holds the address. Signed in as anyone but the owner, you cannot change your own email this way. A new name is also written to the member's account.

### `manage_delete_team_member`

Scope `manage:team:write`. Delete a team member.

Arguments: `member_id`\* string

**Permanent.** Also removes the member's sign-in, calendar connection and service assignments. The owner's record cannot be deleted. Existing appointments are not cancelled and customers are not told: handle them first.

## Services

### `manage_list_services`

Scope `manage:services:read`. List services for the authorized organization.

Arguments: `page_size` integer, `page_token` string

### `manage_create_service`

Scope `manage:services:write`. Create a service.

Arguments: `name`\* string, `description` string, `duration` integer, `image` string, `resource_ids` array, `location_ids` array, `pause_duration` integer, `delivery_mode` string (`in_person` or `video`), `is_treatment_contract` boolean

### `manage_update_service`

Scope `manage:services:write`. Update a service.

Arguments: `service_id`\* string, `name` string, `description` string, `duration` integer, `image` string, `resource_ids` array, `location_ids` array, `pause_duration` integer, `delivery_mode` string (`in_person` or `video`), `is_treatment_contract` boolean

### `manage_delete_service`

Scope `manage:services:write`. Delete a service.

Arguments: `service_id`\* string

**Permanent.** Existing appointments are not cancelled and customers are not told: handle them first.

## Resources

### `manage_list_resources`

Scope `manage:resources:read`. List resources for the authorized organization.

Arguments: `page_size` integer, `page_token` string

### `manage_create_resource`

Scope `manage:resources:write`. Create a resource.

Arguments: `name`\* string, `description` string, `used_in_services` array, `location_id` string, `quantity` integer

### `manage_update_resource`

Scope `manage:resources:write`. Update a resource.

Arguments: `resource_id`\* string, `name` string, `description` string, `used_in_services` array, `location_id` string, `quantity` integer

### `manage_delete_resource`

Scope `manage:resources:write`. Delete a resource.

Arguments: `resource_id`\* string

**Permanent.** Check the appointments that use it first.

## Appointments

### `manage_list_appointments`

Scope `manage:appointments:read`. List appointments for the authorized organization.

Arguments: `page_size` integer, `page_token` string, `team_member_id` string, `service_id` string, `status` string, `start_from` string, `start_to` string

Returns the customer's name, email and phone number. `status` is `scheduled`, `rescheduled` or `cancelled`, or `onhold`: a temporary hold while a customer is booking.

### `manage_get_appointment`

Scope `manage:appointments:read`. Get an appointment by id.

Arguments: `appointment_id`\* string

Returns the customer's name, email and phone number.

### `manage_cancel_appointment`

Scope `manage:appointments:write`. Cancel appointment by id.

Arguments: `appointment_id`\* string

**The customer is emailed.** The team member is notified too, and if the waiting list is on, the freed time is offered to people on it.

### `manage_reschedule_appointment`

Scope `manage:appointments:write`. Reschedule appointment by id.

Arguments: `appointment_id`\* string, `start_time`\* string

**The customer is emailed.** `start_time` is ISO 8601 with an offset. The team member stays the same; a time outside their hours is refused.

### `manage_mark_appointment_attendance`

Scope `manage:appointments:write`. Records or clears a no-show. Works only while attendance tracking is switched on for the organization (off by default).

Arguments: `appointment_id`\* string, `attendance_status`\* string (`no_show` or `unknown`)

## Settings

### `manage_get_settings`

Scope `manage:settings:read`. Get organization settings for the authorized organization.

### `manage_update_mcp_settings`

Scope `manage:settings:write`. Update MCP org settings.

Arguments: `mcp_enabled` boolean, `mcp_read_only` boolean, `mcp_manage_enabled` boolean, `mcp_manage_read_only` boolean

Can switch off the channel you are connected through. After that, only the owner in Settings → MCP or a management API client over REST can switch it on again.

## API clients

### `manage_create_api_client`

Scope `manage:api_clients:write`. Create an API client and return secret once.

Arguments: `label` string, `scopes` array, `active` boolean, `client_type` string (`booking` or `management`)

The secret is returned once. Without further arguments this creates a booking client with no permissions. Only the owner, or a management API client within its own permissions, can create, change or rotate a management key (403 otherwise). Create your own keys in Settings → API Clients.

### `manage_update_api_client`

Scope `manage:api_clients:write`. Update API client metadata.

Arguments: `client_id`\* string, `label` string, `scopes` array, `active` boolean, `client_type` string (`booking` or `management`)

For management keys the rule of `manage_create_api_client` applies.

### `manage_rotate_api_client_secret`

Scope `manage:api_clients:write`. Rotate API client secret and return it once.

Arguments: `client_id`\* string

For management keys the rule of `manage_create_api_client` applies. No new tokens can be fetched with the old secret; tokens already issued work for up to 15 minutes. The new secret is returned once.

### `manage_delete_api_client`

Scope `manage:api_clients:write`. Delete API client.

Arguments: `client_id`\* string

**Permanent.** Deleting a management key is limited to the owner or a management API client, and refused (403) if the key holds permissions you do not. No new tokens can be fetched; tokens already issued work for up to 15 minutes.

## Times

In appointment answers `end_time` includes the pause after the service: it is the end of the blocked window, not the end of the customer's appointment.
