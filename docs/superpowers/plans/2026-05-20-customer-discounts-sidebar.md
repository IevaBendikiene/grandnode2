# Customer Discounts Sidebar Link Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a "Discounts" link to the customer account sidebar navigation that opens a new `/discounts` page listing active promotions for the current store.

**Architecture:** Follows the full account page pattern used by Orders, LoyaltyPoints, etc. — a new `Discounts` enum value in `AccountNavigationEnum`, a `HideDiscounts` flag on `CustomerNavigationModel`, a new `DiscountController` with a `CustomerDiscounts()` action that calls `IDiscountService.GetDiscountsQuery()`, and a new Razor view. The route is registered in `EndpointProvider`. Both the default theme and Theme.Modern sidebar views are updated.

**Tech Stack:** ASP.NET Core 10 MVC, Razor views, Bootstrap icons (`b-icon`), `IDiscountService` from `Grand.Business.Core.Interfaces.Catalog.Discounts`, `IContextAccessor` from `Grand.Infrastructure`.

---

## File Map

| Action | Path | Responsibility |
|--------|------|----------------|
| Modify | `src/Web/Grand.Web/Models/Customer/CustomerNavigationModel.cs` | Add `HideDiscounts` property + `Discounts = 170` enum value |
| Modify | `src/Web/Grand.Web/Features/Handlers/Customers/GetNavigationHandler.cs` | Set `HideDiscounts = false` |
| Modify | `src/Web/Grand.Web/Views/Shared/Components/CustomerNavigation/Default.cshtml` | Add Discounts `<li>` entry |
| Modify | `src/Plugins/Theme.Modern/Views/Modern/Shared/Components/CustomerNavigation/Default.cshtml` | Same Discounts `<li>` entry |
| Modify | `src/Web/Grand.Web/Endpoints/EndpointProvider.cs` | Register `CustomerDiscounts` route |
| Modify | `src/Web/Grand.Web/App_Data/Resources/DefaultLanguage.xml` | Add `account.customerdiscounts` resource (for fresh installs) |
| Create | `src/Web/Grand.Web/Models/Catalog/CustomerDiscountModel.cs` | View model for a single discount row |
| Create | `src/Web/Grand.Web/Controllers/DiscountController.cs` | `CustomerDiscounts()` action |
| Create | `src/Web/Grand.Web/Views/Discount/CustomerDiscounts.cshtml` | Page that lists active discounts |

---

### Task 1: Extend navigation model and enum

**Files:**
- Modify: `src/Web/Grand.Web/Models/Customer/CustomerNavigationModel.cs`

- [ ] **Step 1: Open the file and verify current content**

  File is at `src/Web/Grand.Web/Models/Customer/CustomerNavigationModel.cs`. Current last enum value is `Others = 900` (line 43) and the model has `HideSubAccounts` as its last bool property (line 21).

- [ ] **Step 2: Add `HideDiscounts` to the model and `Discounts = 170` to the enum**

  In `CustomerNavigationModel` (after `HideSubAccounts` on line 21):
  ```csharp
  public bool HideSubAccounts { get; set; }
  public bool HideDiscounts { get; set; }
  ```

  In `AccountNavigationEnum` (after `SubAccounts = 160` on line 42, before `Others = 900`):
  ```csharp
  SubAccounts = 160,
  Discounts = 170,
  Others = 900
  ```

- [ ] **Step 3: Build to verify no compile errors**

  ```bash
  dotnet build src/Web/Grand.Web/Grand.Web.csproj
  ```
  Expected: Build succeeded, 0 errors.

- [ ] **Step 4: Commit**

  ```bash
  git add src/Web/Grand.Web/Models/Customer/CustomerNavigationModel.cs
  git commit -m "feat: add Discounts entry to AccountNavigationEnum and CustomerNavigationModel"
  ```

---

### Task 2: Wire the navigation handler

**Files:**
- Modify: `src/Web/Grand.Web/Features/Handlers/Customers/GetNavigationHandler.cs`

- [ ] **Step 1: Open the file and locate the model initializer**

  File is at `src/Web/Grand.Web/Features/Handlers/Customers/GetNavigationHandler.cs`. The model is built at lines 31–44.

- [ ] **Step 2: Add `HideDiscounts = false` to the model initializer**

  Add `HideDiscounts = false,` inside the object initializer (after the `HideSubAccounts` line):

  ```csharp
  var model = new CustomerNavigationModel {
      HideLoyaltyPoints = !_loyaltyPointsSettings.Enabled,
      HideDeleteAccount = !_customerSettings.AllowUsersToDeleteAccount,
      HideMerchandiseReturns = !_orderSettings.MerchandiseReturnsEnabled,
      HideDownloadableProducts = _customerSettings.HideDownloadableProductsTab,
      HideOutOfStockSubscriptions = _customerSettings.HideOutOfStockSubscriptionsTab,
      HideAuctions = _customerSettings.HideAuctionsTab,
      HideNotes = _customerSettings.HideNotesTab,
      HideDocuments = _customerSettings.HideDocumentsTab,
      HideReviews = _customerSettings.HideReviewsTab,
      HideCourses = _customerSettings.HideCoursesTab,
      HideSubAccounts = _customerSettings.HideSubAccountsTab || !string.IsNullOrEmpty(request.Customer.OwnerId),
      HideDiscounts = false,
      SelectedTab = (AccountNavigationEnum)request.SelectedTabId
  };
  ```

- [ ] **Step 3: Build to verify**

  ```bash
  dotnet build src/Web/Grand.Web/Grand.Web.csproj
  ```
  Expected: Build succeeded, 0 errors.

- [ ] **Step 4: Commit**

  ```bash
  git add src/Web/Grand.Web/Features/Handlers/Customers/GetNavigationHandler.cs
  git commit -m "feat: always show Discounts tab in customer navigation"
  ```

---

### Task 3: Add sidebar link to both theme views

**Files:**
- Modify: `src/Web/Grand.Web/Views/Shared/Components/CustomerNavigation/Default.cshtml`
- Modify: `src/Plugins/Theme.Modern/Views/Modern/Shared/Components/CustomerNavigation/Default.cshtml`

- [ ] **Step 1: Add Discounts `<li>` to the default theme sidebar**

  In `src/Web/Grand.Web/Views/Shared/Components/CustomerNavigation/Default.cshtml`, add after the `HideSubAccounts` block (before the closing `@await Component.InvokeAsync("Widget"...` line at line 130):

  ```cshtml
  @if (!Model.HideSubAccounts)
  {
      <!--todo change class customer-notes to other (change icon???) and mdi mdi-account-supervisor - also change-->
      <li class="customer-subaccounts">
          <a href="@Url.RouteUrl("CustomerSubAccounts")" class="@if (Model.SelectedTab == AccountNavigationEnum.SubAccounts) { <text>active</text> }else { <text>inactive</text> }">
              <b-icon icon="person-plus"></b-icon> <span>@Loc["Account.SubAccounts"]</span>
          </a>
      </li>
  }
  @if (!Model.HideDiscounts)
  {
      <li class="customer-discounts">
          <a href="@Url.RouteUrl("CustomerDiscounts")" class="@if (Model.SelectedTab == AccountNavigationEnum.Discounts) { <text>active</text> }else { <text>inactive</text> }">
              <b-icon icon="tag"></b-icon> <span>@Loc["Account.CustomerDiscounts"]</span>
          </a>
      </li>
  }
  @await Component.InvokeAsync("Widget", new { widgetZone = "account_navigation_after", additionalData = Model })
  ```

- [ ] **Step 2: Add the same `<li>` to Theme.Modern sidebar**

  In `src/Plugins/Theme.Modern/Views/Modern/Shared/Components/CustomerNavigation/Default.cshtml`, add the same block after the `HideSubAccounts` block (before the closing `@await Component.InvokeAsync("Widget"...` line at line 131):

  ```cshtml
  @if (!Model.HideDiscounts)
  {
      <li class="customer-discounts">
          <a href="@Url.RouteUrl("CustomerDiscounts")" class="@if (Model.SelectedTab == AccountNavigationEnum.Discounts) { <text>active</text> }else { <text>inactive</text> }">
              <b-icon icon="tag"></b-icon> <span>@Loc["Account.CustomerDiscounts"]</span>
          </a>
      </li>
  }
  @await Component.InvokeAsync("Widget", new { widgetZone = "account_navigation_after", additionalData = Model })
  ```

- [ ] **Step 3: Build to verify**

  ```bash
  dotnet build src/Web/Grand.Web/Grand.Web.csproj
  ```
  Expected: Build succeeded, 0 errors.

- [ ] **Step 4: Commit**

  ```bash
  git add src/Web/Grand.Web/Views/Shared/Components/CustomerNavigation/Default.cshtml
  git add src/Plugins/Theme.Modern/Views/Modern/Shared/Components/CustomerNavigation/Default.cshtml
  git commit -m "feat: add Discounts link to customer sidebar navigation"
  ```

---

### Task 4: Register the route

**Files:**
- Modify: `src/Web/Grand.Web/Endpoints/EndpointProvider.cs`

- [ ] **Step 1: Add `CustomerDiscounts` route inside `RegisterAccountRoute`**

  In `src/Web/Grand.Web/Endpoints/EndpointProvider.cs`, inside the `RegisterAccountRoute` method, add a new route entry. Find any existing route (e.g. `CustomerInfo`) and add after it:

  ```csharp
  endpointRouteBuilder.MapControllerRoute("CustomerDiscounts",
      pattern + "discounts/",
      new { controller = "Discount", action = "CustomerDiscounts" });
  ```

- [ ] **Step 2: Build to verify**

  ```bash
  dotnet build src/Web/Grand.Web/Grand.Web.csproj
  ```
  Expected: Build succeeded, 0 errors.

- [ ] **Step 3: Commit**

  ```bash
  git add src/Web/Grand.Web/Endpoints/EndpointProvider.cs
  git commit -m "feat: register /discounts route for customer discounts page"
  ```

---

### Task 5: Create the CustomerDiscountModel

**Files:**
- Create: `src/Web/Grand.Web/Models/Catalog/CustomerDiscountModel.cs`

- [ ] **Step 1: Create the model file**

  ```csharp
  using Grand.Infrastructure.Models;

  namespace Grand.Web.Models.Catalog;

  public class CustomerDiscountModel : BaseModel
  {
      public string Name { get; set; }
      public bool UsePercentage { get; set; }
      public double DiscountPercentage { get; set; }
      public double DiscountAmount { get; set; }
      public string CurrencyCode { get; set; }
      public DateTime? EndDateUtc { get; set; }
      public bool RequiresCouponCode { get; set; }
  }
  ```

- [ ] **Step 2: Build to verify**

  ```bash
  dotnet build src/Web/Grand.Web/Grand.Web.csproj
  ```
  Expected: Build succeeded, 0 errors.

- [ ] **Step 3: Commit**

  ```bash
  git add src/Web/Grand.Web/Models/Catalog/CustomerDiscountModel.cs
  git commit -m "feat: add CustomerDiscountModel for discount listing page"
  ```

---

### Task 6: Create DiscountController

**Files:**
- Create: `src/Web/Grand.Web/Controllers/DiscountController.cs`

- [ ] **Step 1: Create the controller**

  ```csharp
  using Grand.Business.Core.Interfaces.Catalog.Discounts;
  using Grand.Infrastructure;
  using Grand.SharedKernel.Attributes;
  using Grand.Web.Common.Controllers;
  using Grand.Web.Common.Filters;
  using Grand.Web.Common.Security.Authorization;
  using Grand.Web.Models.Catalog;
  using Microsoft.AspNetCore.Mvc;

  namespace Grand.Web.Controllers;

  [DenySystemAccount]
  [ApiGroup(SharedKernel.Extensions.ApiConstants.ApiGroupNameV2)]
  public class DiscountController : BasePublicController
  {
      private readonly IDiscountService _discountService;
      private readonly IContextAccessor _contextAccessor;

      public DiscountController(IDiscountService discountService, IContextAccessor contextAccessor)
      {
          _discountService = discountService;
          _contextAccessor = contextAccessor;
      }

      [HttpGet]
      [CustomerGroupAuthorize(SystemCustomerGroupNames.Registered)]
      public virtual async Task<IActionResult> CustomerDiscounts()
      {
          var storeId = _contextAccessor.StoreContext.CurrentStore.Id;
          var allDiscounts = await _discountService.GetDiscountsQuery(discountType: null, storeId: storeId);

          var now = DateTime.UtcNow;
          var model = allDiscounts
              .Where(d => d.IsEnabled
                  && (d.StartDateUtc == null || d.StartDateUtc <= now)
                  && (d.EndDateUtc == null || d.EndDateUtc >= now))
              .Select(d => new CustomerDiscountModel {
                  Name = d.Name,
                  UsePercentage = d.UsePercentage,
                  DiscountPercentage = d.DiscountPercentage,
                  DiscountAmount = d.DiscountAmount,
                  CurrencyCode = d.CurrencyCode,
                  EndDateUtc = d.EndDateUtc,
                  RequiresCouponCode = d.RequiresCouponCode
              })
              .ToList();

          return View(model);
      }
  }
  ```

- [ ] **Step 2: Build to verify**

  ```bash
  dotnet build src/Web/Grand.Web/Grand.Web.csproj
  ```
  Expected: Build succeeded, 0 errors.

- [ ] **Step 3: Commit**

  ```bash
  git add src/Web/Grand.Web/Controllers/DiscountController.cs
  git commit -m "feat: add DiscountController with CustomerDiscounts action"
  ```

---

### Task 7: Create the CustomerDiscounts view

**Files:**
- Create: `src/Web/Grand.Web/Views/Discount/CustomerDiscounts.cshtml`

- [ ] **Step 1: Create the Views/Discount directory and view file**

  ```cshtml
  @model IList<CustomerDiscountModel>
  @inject IPageHeadBuilder pagebuilder
  @{
      Layout = "_TwoColumns";
      pagebuilder.AddTitleParts(Loc["Account.CustomerDiscounts"]);
  }
  <div class="page customer-discounts-page col-12 px-0">
      <h1 class="h2 generalTitle">@Loc["Account.CustomerDiscounts"]</h1>
      @if (Model.Any())
      {
          <div class="table-responsive">
              <table class="table table-hover">
                  <thead>
                      <tr>
                          <th>@Loc["Account.CustomerDiscounts.Name"]</th>
                          <th>@Loc["Account.CustomerDiscounts.Discount"]</th>
                          <th>@Loc["Account.CustomerDiscounts.ValidUntil"]</th>
                          <th>@Loc["Account.CustomerDiscounts.CouponRequired"]</th>
                      </tr>
                  </thead>
                  <tbody>
                      @foreach (var discount in Model)
                      {
                          <tr>
                              <td>@discount.Name</td>
                              <td>
                                  @if (discount.UsePercentage)
                                  {
                                      <span>@discount.DiscountPercentage%</span>
                                  }
                                  else
                                  {
                                      <span>@discount.DiscountAmount @discount.CurrencyCode</span>
                                  }
                              </td>
                              <td>
                                  @if (discount.EndDateUtc.HasValue)
                                  {
                                      @discount.EndDateUtc.Value.ToString("d")
                                  }
                                  else
                                  {
                                      <span>-</span>
                                  }
                              </td>
                              <td>
                                  @if (discount.RequiresCouponCode)
                                  {
                                      <b-icon icon="check-circle" class="text-success"></b-icon>
                                  }
                                  else
                                  {
                                      <b-icon icon="dash-circle" class="text-muted"></b-icon>
                                  }
                              </td>
                          </tr>
                      }
                  </tbody>
              </table>
          </div>
      }
      else
      {
          <p class="text-muted">@Loc["Account.CustomerDiscounts.NoDiscounts"]</p>
      }
  </div>
  ```

- [ ] **Step 2: Build to verify**

  ```bash
  dotnet build src/Web/Grand.Web/Grand.Web.csproj
  ```
  Expected: Build succeeded, 0 errors.

- [ ] **Step 3: Commit**

  ```bash
  git add src/Web/Grand.Web/Views/Discount/CustomerDiscounts.cshtml
  git commit -m "feat: add CustomerDiscounts view"
  ```

---

### Task 8: Add localization resources to DefaultLanguage.xml

**Files:**
- Modify: `src/Web/Grand.Web/App_Data/Resources/DefaultLanguage.xml`

> Note: `DefaultLanguage.xml` is UTF-16 LE encoded. Open it in a hex-aware editor or use the Write tool to append — do NOT use a plain text editor that strips the BOM. The safest approach is to grep for an adjacent existing key and use the Edit tool to insert after it.

- [ ] **Step 1: Find the insertion point**

  Search for `account.customeraddresses` in `DefaultLanguage.xml` to find a nearby anchor. The resources are alphabetically ordered by name attribute.

- [ ] **Step 2: Insert the five new resource entries after the last `account.customer*` entry**

  Find the existing entry for `account.customerinfo` (or any `account.customer*` close alphabetically to `account.customerdiscounts`) and insert after it:

  ```xml
  	<Resource Name="account.customerdiscounts" Area="Front">
  		<Value>Discounts</Value>
  	</Resource>
  	<Resource Name="account.customerdiscounts.couponrequired" Area="Front">
  		<Value>Coupon required</Value>
  	</Resource>
  	<Resource Name="account.customerdiscounts.discount" Area="Front">
  		<Value>Discount</Value>
  	</Resource>
  	<Resource Name="account.customerdiscounts.name" Area="Front">
  		<Value>Name</Value>
  	</Resource>
  	<Resource Name="account.customerdiscounts.nodiscounts" Area="Front">
  		<Value>No active discounts available at this time.</Value>
  	</Resource>
  	<Resource Name="account.customerdiscounts.validuntil" Area="Front">
  		<Value>Valid until</Value>
  	</Resource>
  ```

  > The `@Loc["Account.CustomerDiscounts"]` helper lowercases the key before looking it up, so `Account.CustomerDiscounts` and `account.customerdiscounts` resolve to the same record.

- [ ] **Step 3: Build to verify (the XML is a data file, not compiled — build verifies nothing changed in C# code)**

  ```bash
  dotnet build src/Web/Grand.Web/Grand.Web.csproj
  ```
  Expected: Build succeeded, 0 errors.

- [ ] **Step 4: Commit**

  ```bash
  git add src/Web/Grand.Web/App_Data/Resources/DefaultLanguage.xml
  git commit -m "feat: add Account.CustomerDiscounts localization resources"
  ```

---

### Task 9: Final end-to-end build verification

- [ ] **Step 1: Build the full solution**

  ```bash
  dotnet build GrandNode.sln
  ```
  Expected: Build succeeded, 0 errors.

- [ ] **Step 2: Run the full test suite**

  ```bash
  dotnet test GrandNode.sln
  ```
  Expected: All tests pass. 0 failed.

- [ ] **Step 3: Verify the route exists at runtime (optional smoke test)**

  Start the app:
  ```bash
  dotnet run --project src/Web/Grand.Web
  ```
  Navigate to `http://localhost:5000/discounts` while logged in as a registered customer.
  Expected: Page renders with title "Discounts" and either a table of active discounts or the "No active discounts" message.

  The sidebar on any account page (e.g. `/customer/info`) should show a "Discounts" link that highlights as active when on `/discounts`.
