# Customer Discounts Sidebar & Page — Design Spec

**Goal:** Expose active store discounts to logged-in customers via a new "My Discounts" sidebar link and dedicated account page at `/account/discounts/`.

**Architecture:** Follows the full account page pattern (Orders, LoyaltyPoints, etc.) — extend the navigation enum and model, wire the handler, register a route, create a controller + view model + Razor view, and update both sidebar views. An admin toggle mirrors the pattern used for Auctions, Notes, and other hideable tabs.

**Tech Stack:** ASP.NET Core 10 MVC, Razor views, BootstrapVue `b-icon`, inline SVG for the dollar-sign icon, `IDiscountService` from `Grand.Business.Core.Interfaces.Catalog.Discounts`, `IContextAccessor` from `Grand.Infrastructure`.

---

## Navigation Extension

`AccountNavigationEnum` gains a `Discounts = 170` value (between `SubAccounts = 160` and `Others = 900`).

`CustomerNavigationModel` gains a `HideDiscounts` bool property.

`GetNavigationHandler` sets `HideDiscounts` from `CustomerSettings.HideDiscountsTab` — when the admin enables that flag, the link is hidden for all customers (consistent with `HideAuctionsTab`, `HideNotesTab`, etc.). Default is `false` (always visible).

Both sidebar views add a `<li class="customer-discounts">` entry after the Sub Accounts item. The icon is an inline SVG dollar-sign (`viewBox="0 0 16 16"`, `fill="currentColor"`, same `1em` dimensions as other `b-icon` elements). The link label is "My Discounts" (hardcoded — localization keys in `DefaultLanguage.xml` only seed on fresh installs and the existing database does not pick them up).

---

## Routing & Controller

Route registered in `EndpointProvider.RegisterAccountRoute`:

```
name:    CustomerDiscounts
pattern: {storePattern}account/discounts/
target:  DiscountController.CustomerDiscounts (GET)
```

`DiscountController` resides in `Grand.Web.Controllers`. It:
- Carries `[DenySystemAccount]` and `[CustomerGroupAuthorize(SystemCustomerGroupNames.Registered)]`
- Reads `storeId` from `IContextAccessor.StoreContext.CurrentStore.Id`
- Calls `IDiscountService.GetDiscountsQuery(storeId: storeId)`
- Filters to active discounts: `IsEnabled == true`, `StartDateUtc <= now` (or null), `EndDateUtc >= now` (or null)
- Maps to `IList<CustomerDiscountModel>` and returns the view

---

## View Model

`CustomerDiscountModel` (in `Grand.Web.Models.Catalog`):

| Property | Type | Notes |
|---|---|---|
| `Name` | `string` | Display name |
| `UsePercentage` | `bool` | Drives which amount field to show |
| `DiscountPercentage` | `double` | Shown when `UsePercentage` is true |
| `DiscountAmount` | `double` | Shown when `UsePercentage` is false |
| `CurrencyCode` | `string` | Appended to fixed amount |
| `EndDateUtc` | `DateTime?` | Null renders as `–` |
| `RequiresCouponCode` | `bool` | Shown as check/dash icon |

---

## Discounts Page

`Views/Discount/CustomerDiscounts.cshtml`:
- `Layout = "_TwoColumns"` (matches other account pages; sidebar rendered via `CustomerNavigation` component with `selectedTabId = AccountNavigationEnum.Discounts`)
- Page heading: `<h1 class="h2 generalTitle">My discounts</h1>`
- Non-empty state: responsive Bootstrap table with columns — Name, Discount, Valid Until, Coupon Required
- Empty state: `<p class="text-muted">No discounts at the moment</p>`
- Coupon Required column uses `b-icon check-circle text-success` / `b-icon dash-circle text-muted`

---

## Admin Control

`CustomerSettings.HideDiscountsTab` (bool, default `false`) is surfaced as a checkbox in the admin Customer Settings panel. When `true`, `GetNavigationHandler` sets `HideDiscounts = true` and the sidebar link is not rendered. This mirrors the existing pattern for all other hideable account tabs.

---

## Files Changed

| Action | Path |
|--------|------|
| Modify | `src/Web/Grand.Web/Models/Customer/CustomerNavigationModel.cs` |
| Modify | `src/Web/Grand.Web/Features/Handlers/Customers/GetNavigationHandler.cs` |
| Modify | `src/Web/Grand.Web/Views/Shared/Components/CustomerNavigation/Default.cshtml` |
| Modify | `src/Plugins/Theme.Modern/Views/Modern/Shared/Components/CustomerNavigation/Default.cshtml` |
| Modify | `src/Web/Grand.Web/Endpoints/EndpointProvider.cs` |
| Modify | `src/Web/Grand.Web/App_Data/Resources/DefaultLanguage.xml` |
| Modify | `src/Web/Grand.Web.Admin` (CustomerSettings HideDiscountsTab checkbox) |
| Create | `src/Web/Grand.Web/Models/Catalog/CustomerDiscountModel.cs` |
| Create | `src/Web/Grand.Web/Controllers/DiscountController.cs` |
| Create | `src/Web/Grand.Web/Views/Discount/CustomerDiscounts.cshtml` |
