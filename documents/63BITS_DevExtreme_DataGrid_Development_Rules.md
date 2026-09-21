# DevExtreme DataGrid Development Rules

## Table of Contents

1. [Purpose](#1-purpose)
2. [Scope](#2-scope)
3. [Prerequisites](#3-prerequisites)
4. [Page Structure Rule](#4-page-structure-rule)
5. [Model Rules](#5-model-rules)
   - [5.1 Location and File Naming](#51-location-and-file-naming)
   - [5.2 ViewModel Nesting Structure](#52-viewmodel-nesting-structure)
   - [5.3 GridItem Rules](#53-griditem-rules)
   - [5.4 GridModel Rules](#54-gridmodel-rules)
   - [5.5 Column Configuration Rules](#55-column-configuration-rules)
   - [5.6 ViewModel Rules](#56-viewmodel-rules)
   - [5.7 Required Method Rules](#57-required-method-rules)
   - [5.8 AjaxResponse Rule](#58-ajaxresponse-rule)
6. [Controller Rules](#6-controller-rules)
   - [6.1 Admin Controller Inheritance Rule](#61-admin-controller-inheritance-rule)
   - [6.2 Admin Controller Namespace Rule](#62-admin-controller-namespace-rule)
   - [6.3 Admin Routing Rule](#63-admin-routing-rule)
   - [6.4 PluginsClient Rule](#64-pluginsclient-rule)
   - [6.5 DevExtremeSubmitModelKeyValues63 Rule](#65-devextremesubmitmodelkeyvalues63-rule)
   - [6.6 Grid Result Rule](#66-grid-result-rule)
7. [View Rule](#7-view-rule)
8. [JavaScript Rules](#8-javascript-rules)
   - [8.1 File Location and Naming](#81-file-location-and-naming)
   - [8.2 Model Object Rule](#82-model-object-rule)
   - [8.3 Script Placement Rule](#83-script-placement-rule)
9. [Permissions Rules](#9-permissions-rules)
10. [Compliance and Enforcement](#10-compliance-and-enforcement)

---

<br>

## 1. Purpose

This document defines mandatory rules for creating and working with **DevExtreme DataGrid**-based administration listing pages in the 63BITS platform.

Its purpose is to ensure:

- Consistent structure across all admin listing pages
- Predictable Model/View/Controller/JavaScript organization
- Correct integration between the DataGrid, the server, and the permissions engine

Compliance with this policy is **mandatory for all developers** building admin grid pages.

<br>

## 2. Scope

This policy applies to:

- All administration listing pages implemented with a DevExtreme DataGrid
- All Models, Controllers, Views, and JavaScript files that support those pages
- All developers building or modifying admin CRUD grids

<br>

## 3. Prerequisites

Before implementing a DataGrid page, any required lookup/reference data must already be retrievable from the database and repository layer.

1. Create the necessary database function (e.g. a table function such as `CategoriesList()`) that returns the reference data needed for lookup columns.
2. Add the corresponding DTO (e.g. `CategoriesListDTO`) in **SixtyThreeBits.Core**.
3. Add a matching method (e.g. `CategoriesList()`) to the relevant Repository class.

<br>

## 4. Page Structure Rule

Every DataGrid-based admin listing page must follow this standard layout:

- **Add Button** — visible only when the user has permission.
- **DevExtreme DataGrid**, composed of:
  - A **Command Column** with Edit and Delete buttons.
  - A **Custom Column** with a navigation link to the item's details/properties page.
  - One column per data attribute, using the appropriate DevExtreme column type:
    - Text field → regular column
    - Category/reference field → Lookup (drop-down) column
    - Currency/number field → Numeric column
    - Boolean field → Checkbox column
    - Date field → Date picker column

This layout must be followed for all administration listing pages, not only Products.

<br>

## 5. Model Rules

<br>

### 5.1 Location and File Naming

- Grid page models must be created under **SixtyThreeBits.Web → Models → Admin → \<ModuleName\>**.
- The file must be named **\<ModuleName\>AdminModel.cs**.
- The class must inherit from `AdminModelBase`.

<br>

### 5.2 ViewModel Nesting Structure

Every model backing a DevExtreme DataGrid page must follow this exact nesting structure:

- `<ModuleName>AdminModel`
  - `ViewModel`
    - `GridModel`
      - `GridItem`

Class properties and methods must be built **from the innermost level outward**: start with `GridItem`, then `GridModel`, then `ViewModel`, and finish with the outermost `<ModuleName>AdminModel` class.

<br>

### 5.3 GridItem Rules

1. `GridItem` must always be a `record`.
2. Its properties must always be declared using `get; init;`.
3. Each property of `GridItem` must correspond to exactly one column of the grid.

<br>

### 5.4 GridModel Rules

1. Any lookup/reference data (e.g. categories) needed by the grid must be stored in a private readonly field (e.g. `_categories`) using `ReadOnlyCollection<KeyValueTuple<TKey, string>>`, assigned through the constructor.
   - `KeyValueTuple` (from `SixtyThreeBits.Libraries`) must be used for all drop-down/lookup data sources.
2. `GridModel` must inherit from `DevExtremeGridModelBase63<GridModel.GridItem>`, providing its own `GridItem` as the generic type.
3. Inheriting from `DevExtremeGridModelBase63` requires implementing a `Render(IHtmlHelper html)` method via `override`. This method is called from the View to render the DataGrid.
4. Grid setup inside `Render` must follow this order:
   1. Create the grid with `CreateGridWithStartupValues(html: html, keyFieldName: nameof(GridItem.<KeyProperty>))`.
   2. Set the grid's unique JavaScript name with `.ID("<GridName>")`.
   3. Register the initialization callback with `.OnInitialized("model.onGridInit")`.
   4. Define columns (see [5.5](#55-column-configuration-rules)).

<br>

### 5.5 Column Configuration Rules

Configure columns using the corresponding custom extension method for each type:

| Column Type | Method |
|---|---|
| Details link column | `columns.Add().InitDetailsUrlCellTemplate(nameof(GridItem.<UrlProperty>))` |
| Text column | `columns.AddFor(m => m.<Property>)` |
| Required text column | Add `.ValidationRules(options => options.AddRequired())` |
| Lookup/drop-down column | `columns.AddFor(m => m.<Property>).InitLookupColumn(data: _<lookupField>)` |
| Numeric column | `columns.AddFor(m => m.<Property>).InitNumberColumn(format: DevExtremeExtensions63.NumberColumnFormat.<Format>)` |
| Checkbox column | `columns.AddFor(m => m.<Property>).InitCheckboxColumn()` |
| Date column | `columns.AddFor(m => m.<Property>).InitDateColumn(format: DevExtremeExtensions63.DateColumnFormat.<Format>)` |
| Non-editable column | Chain `.AllowEditing(false)` (e.g. on system-generated dates) |
| Filler/spacer column | `columns.Add()` (used only to fill empty horizontal space) |

Rules:

- Only custom 63BITS extension methods (`InitLookupColumn`, `InitNumberColumn`, `InitCheckboxColumn`, `InitDateColumn`, `InitDetailsUrlCellTemplate`) must be used to configure these column types — do not configure them with raw DevExtreme options.
- System-generated or non-user-editable fields (e.g. Date Created) must have `.AllowEditing(false)`.

<br>

### 5.6 ViewModel Rules

The `ViewModel` class must expose:

- `IsAddNewButtonVisible` (`bool`) — controls visibility of the Add button, driven by permissions.
- `Grid` (`GridModel`) — the grid instance rendered by the View.

<br>

### 5.7 Required Method Rules

Every model supporting DevExtreme DataGrid List/Add/Update/Delete must implement exactly five methods:

1. **`GetViewModel`** — builds and returns the `ViewModel` for the initial page render (Razor View). Must:
   - Retrieve lookup/reference data via the repository and pass it into `GridModel`.
   - Assign `UrlLoad`, `UrlAddNew`, `UrlUpdate`, and `UrlDelete` on the grid.
   - Set button visibility using `User.HasPermission(url)` against each grid URL.
2. **`Grid`** — retrieves the list of items via the repository and returns them as `AjaxResponse.Data` (a list of `GridItem`).
3. **`GridAdd`** — accepts `DevExtremeSubmitModelKeyValues63 submitModel`, deserializes `submitModel.Values` into `GridItem`, and calls the repository's IUD method with `databaseAction: INSERT` and a `null` key.
4. **`GridUpdate`** — same as `GridAdd`, except: capture the key from `submitModel.Key`, use `databaseAction: UPDATE`, and pass the non-null key.
5. **`GridDelete`** — capture the key from `submitModel.Key`, call the repository's IUD method with `databaseAction: DELETE` and `product/item: null`.

For `GridAdd`, `GridUpdate`, and `GridDelete`, after calling the repository, always set:

```csharp
viewModel.IsSuccess = !repository.IsError;
viewModel.Data = repository.ErrorMessage;
```

<br>

### 5.8 AjaxResponse Rule

All methods invoked via AJAX from the DataGrid (`Grid`, `GridAdd`, `GridUpdate`, `GridDelete`) must return an `AjaxResponse` instance (from `SixtyThreeBits.Libraries`) as the viewModel, exposing only:

1. `bool IsSuccess`
2. `dynamic Data`

<br>

## 6. Controller Rules

<br>

### 6.1 Admin Controller Inheritance Rule

All admin-level controllers must inherit from `AdminControllerBase`, with the page's model set as the generic type.

<br>

### 6.2 Admin Controller Namespace Rule

All admin-level controllers must use the namespace `SixtyThreeBits.Web.Controllers.Admin`.

<br>

### 6.3 Admin Routing Rule

- All admin-level routes must follow the `"admin/module-name"` pattern (class-level `[Route]`).
- Controller file must be created at **SixtyThreeBits.Web → Controllers → Admin → \<ModuleName\> → \<ModuleName\>AdminController.cs**.
- Each action (`Products`/index, `Grid`, `GridAdd`, `GridUpdate`, `GridDelete`) must have its own `[Route]` attribute.

<br>

### 6.4 PluginsClient Rule

Any page using a DevExtreme DataGrid must enable the plugin in the page action:

```csharp
Model.PluginsClient.EnableDevextreme(true);
```

<br>

### 6.5 DevExtremeSubmitModelKeyValues63 Rule

`GridAdd`, `GridUpdate`, and `GridDelete` action methods must accept a `DevExtremeSubmitModelKeyValues63 submitModel` parameter, which exposes exactly:

1. `string Key` — the unique identifier sent by the grid.
2. `string Values` — a JSON string matching the `GridItem` properties.

<br>

### 6.6 Grid Result Rule

Controller actions must convert the `AjaxResponse` returned by the model into the JSON format DevExtreme expects, using:

- `return DevExtremeGridResult(viewModel);` — only for read operations (loading grid data).
- `return DevExtremeGridActionResult(viewModel);` — only for Add, Update, or Delete operations.

<br>

## 7. View Rule

- View files must be created at **SixtyThreeBits.Web → Views → Admin → \<ModuleName\> → \<ModuleName\>AdminView.cshtml**.
- The view must declare `@model <ModuleName>AdminModel.ViewModel`.
- The Add button must be conditionally rendered based on `Model.IsAddNewButtonVisible`.
- The grid must be rendered by calling `@Model.Grid.Render(Html)`.

<br>

## 8. JavaScript Rules

<br>

### 8.1 File Location and Naming

- Page-specific JavaScript must be created at **SixtyThreeBits.Web → wwwroot → js → admin → \<module\> → \<ModuleName\>AdminView.js**.
- The JavaScript file name and path must exactly replicate the Razor View's name and path.
- The file must contain only page-specific logic — no generic or reusable code.

<br>

### 8.2 Model Object Rule

- Every page-specific JavaScript file must begin by defining a `const model` object holding all page properties and functions, to avoid polluting the global scope.
- `model` must expose a `grid` property (initialized `null`) and an `onGridInit(e)` handler that:
  - Assigns `model.grid = e.component`.
  - Calls `globals.devexpress.setGridFullHeight(e.component)`.
- `onGridInit` must be wired up server-side via `.OnInitialized("model.onGridInit")` on the `GridModel.Render` method (see [5.4](#54-gridmodel-rules)).
- Any DevExtreme DataGrid API method must be invoked through the stored `model.grid` reference (e.g. `model.grid.addRow()`).
- UI event bindings (e.g. the Add button click) must be registered inside jQuery's `$(function () { ... })` document-ready callback.

<br>

### 8.3 Script Placement Rule

- The page's JavaScript file must be included inside a `@section FooterSection { ... }` block in the Razor View.
- This ensures the script loads just before the closing `</body>` tag, after the DOM is fully loaded.

<br>

## 9. Permissions Rules

Administration pages, menu items, grids, and buttons are all permission-based. Before a grid page can be used, developers must:

1. Register the page itself in the permissions registry:
   - **Caption** — the page title / menu item text.
   - **Page Url** — the route without domain (e.g. `/admin/products`).
   - **Sort Index** — next available sort index.
   - **Menu Item** — checked, if the page must appear in the left menu.
2. Register a permission for each grid AJAX action, nested under the page permission, matching the routes exactly (Grid, Grid Add, Grid Update, Grid Delete).
3. Assign the newly registered permissions to the relevant role(s) via **Role → Permissions**.
4. Require the user to relogin before the page/menu item becomes visible.

`GetViewModel()` must use `User.HasPermission(url)` against each grid URL to determine Add/Update/Delete button visibility (see [5.7](#57-required-method-rules)).

<br>

## 10. Compliance and Enforcement

- All developers are responsible for compliance with this policy when building or modifying DevExtreme DataGrid admin pages.
- Deviations from the Model/View/Controller/JavaScript structure defined here (e.g. skipping the `GridItem`/`GridModel`/`ViewModel` nesting, using raw DevExtreme configuration instead of the 63BITS extension methods, or omitting the `AjaxResponse` wrapper) must be corrected before merge.
- Permissions for every grid CRUD action must exist and be verified before a page is considered complete.
