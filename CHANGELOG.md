# Changelog

All notable changes to `datagrid-views` will be documented in this file.

## 0.1.0 - 2026-12-23

The first release: saved, private views of a data grid's hidden columns, sorts, filters and page size, kept per section of the host application. It requires PHP 8.4, `dashworthy/visualizations` ^1.0 (and so Laravel 13) and `dashworthy/foundry` ^0.1.0.

### Added

- The `datagrid_views` table, as a migration published with the `datagrid-views-migrations` tag, with the `DatagridView` model and its factory. A view name is unique, ignoring case, per owner, grid and section.
- Sections. A host enum implements `Contracts\DefinesDatagridViewSection`, and each case returns its access rules, a `Contracts\GovernsDatagridViewAccess`: `ownerFor()`, `canUse()` and `scopeVisible()`. The enums are listed under `sections` in `config/datagrid-views.php`. A grid whose section is not listed, or whose key two listed enums share, refuses every view request.
- `Contracts\HasDatagridViews`, which extends visualizations' `HandlesDataGridViews`, and the `Concerns\InteractsWithDatagridViews` trait. For a grid that uses both, `Route::dataGrid()` mounts six view routes: list, store, update, destroy, set default and clear default. The package registers no routes of its own.
- The trait adds `views: true` to the grid's schema.
- Each write runs through a foundry action: `CreateDatagridViewAction`, `UpdateDatagridViewAction`, `DeleteDatagridViewAction`, `SetDefaultDatagridViewAction` and `ClearDefaultDatagridViewAction`.
- Saved state uses visualizations' wire shapes. `filter_sets`, `sorts` and `visibility` tell `null` (not saved) from `[]` (explicitly none).
- Access: a guest gets a 401, an actor refused by `canUse()` gets a 403, and a view of another owner, section or grid answers 404, as an unknown id does. A grid's own permission also gates its views.
