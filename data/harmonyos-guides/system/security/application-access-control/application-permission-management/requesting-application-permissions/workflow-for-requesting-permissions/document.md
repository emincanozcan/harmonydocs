# Workflow for Requesting Permissions

You need to determine whether your application needs related permissions before accessing data or performing an operation. If permissions are required, request the permissions in the application installation package.

The level and [authorization mode](../../application-permission-management-overview/document.md#authorization-mode) of each permission are different. Therefore, the permission application mode is also different. Before requesting a permission, you need to:

1.  Confirm the permission name based on the **Required permissions** or **@permission** field in the API, and verify the permission type by searching the [permission list](../../application-permissions/document.md) page.
2.  Request the permission by following the corresponding operation path.

You can request a permission based on its level and authorization mode by referring to the following operation paths.

#### Applications

| Permission Type | Authorization Mode | Operation Path |
| :-- | :-- | :-- |
| [Open system\_grant permission](../../application-permissions/open-system-grant-permissions/document.md) | system\_grant | [Declare permission](../declaring-permissions/document.md) > Access API |
| [Open user\_grant permission](../../application-permissions/open-user-grant-permissions/document.md) | user\_grant | [Declare permission](../declaring-permissions/document.md) > [Request user authorization](../requesting-user-authorization/document.md) > Access API |
| [restricted permission (system authorization)](../../application-permissions/restricted-permissions/document.md) | system\_grant | [Requesting restricted permissions](../requesting-restricted-permissions/document.md) > [Declare permission](../declaring-permissions/document.md) > Access API |
| [restricted permission (user authorization)](../../application-permissions/restricted-permissions/document.md) | user\_grant | [Requesting restricted permissions](../requesting-restricted-permissions/document.md) > [Declare permission](../declaring-permissions/document.md) > [Request user authorization](../requesting-user-authorization/document.md) > Access API |
