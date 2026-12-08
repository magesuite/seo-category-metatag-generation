# MageSuite_SeoCategoryMetatagGeneration

## Overview

- Module: `MageSuite_SeoCategoryMetatagGeneration`
- Namespace: `MageSuite\SeoCategoryMetatagGeneration`
- Package: `creativestyle/magesuite-seo-category-metatag-generation`
- GitLab repo: `magesuite/seo-category-metatag-generation`
- Project: reusable MageSuite module (optional)
- Depends on:
  - `MageSuite_DynamicDirectives`: `{{...}}` directive pool and `DirectiveApplier` that resolve the patterns
  - `MageSuite_SeoLinkMasking`: `Service\FilterableAttributesProvider` used by the `filter_values` directive
  - not in `module.xml`: `Magento_Catalog`, `Magento_Rule` (rule and condition base classes), `Magento_SalesRule` (`sales_rule/promo_quote/newConditionHtml` controller for adding conditions, `Combine` type), `Magento_CatalogRule` (`promo/fieldset.phtml`), `Magento_Cms` (store view options), `Magento_Store`
- Admin config: MageSuite tab, section `seo` (shared with the other SEO modules), group `category_metatag_generation`
- ACL: `MageSuite_SeoCategoryMetatagGeneration::configuration` (config section only; rule controllers have no own resource)
- Config reader: `Helper/Configuration.php`

## Summary

Generates category meta title, meta description and their Open Graph counterparts on the storefront from patterns with `{{category_name}}` and `{{filter_values}}` directives, used when the category field is empty. Per category, admins can add rules with layered-navigation filter conditions ("filter is selected", "filter value"), store views and a sort order; the first matching rule supplies the title and description for filtered category pages. Rules are managed from the category edit form (SEO fieldset) in a separate rule form.

## Features

### 1. Meta tag replacement on Category::getData

- Entry: `Plugin/Catalog/Model/Category/UpdateMetatags.php`, `afterGetData` on `Magento\Catalog\Model\Category`, `etc/frontend/di.xml`, `update_metatags`, sortOrder 10
- Config: `seo/category_metatag_generation/is_enabled` (default `0`), `meta_title`, `meta_description` (no defaults); read as one array at store scope and memoised in the helper
- Logic:
  - only keys `meta_title`, `meta_description`, `og_title`, `og_description` (`etc/di.xml`, `keys` argument); `MetatagPool` maps the og keys to the same `Model/Metatag/MetaTitle.php` / `MetaDescription.php`
  - no matching rule and category value filled → category value
  - matching rule with a non-empty value → rule value, even when the category field is filled
  - otherwise → config pattern; the result always goes through `DirectiveApplier`, so directives also work in category fields and rules
- Gotchas:
  - a matching rule with an empty title/description falls through to the config pattern and ignores the category value, although the rule form notice says "Leave empty to use data from category/global settings"
  - the plugin runs for every category model in the frontend area (menus, widgets), but rules and directives use `current_category` from the registry, so other categories on the page get the current category's rule and name
  - with the module disabled, rules are not applied either

### 2. Directives

- Entry: `etc/di.xml`, `MageSuite\DynamicDirectives\Model\Pool` `directives`: `category_name` (`Model/Directive/Directives/Category/Name.php`), `filter_values` (`Model/Directive/Directives/Filter/Values.php`)
- Logic:
  - `filter_values` returns the first query parameter that is a filterable attribute of the current category (first value for arrays), `ucfirst`, raw as in the URL
- Gotchas:
  - the admin comment says `{{filter_values}}` returns all selected filters; it returns only the first one

### 3. Filter-based rules

- Entry: `Service/RuleResolver.php` (called by the metatag models), `Model/Rule.php` (`Magento\Rule\Model\AbstractModel`), conditions in `Model/Rule/Condition/`
- DB: `category_metatag_generation_rule` (name, meta_title, meta_description, conditions_serialized, category_id, sort_order), `category_metatag_generation_rule_store` (rule_id, store_id, FK cascade)
- Logic:
  - rules of the current category for store 0 or the current store, sorted by `sort_order` ascending; first rule whose conditions validate wins
  - validated object `Model/FilterSelection.php`: `is_selected_<param>` = true for every request param, `<attribute>` = option ID(s) found by matching the param value against option labels of filterable attributes
  - the result (also `null`) is cached in the registry (`applied_metatag_generation_rule`, `metatag_generation_rule_was_processed`) for the request
- Gotchas:
  - param values must equal option labels exactly as `getOptions()` returns them in the store; values rewritten by link masking (lowercase, UTF-friendly, space replacement) only match when the request params are already the real labels
  - `getFilterSelection()` loads all filterable attributes with their options on every filtered category request that has rules
  - static `$appliedRule` / `$rulesWereProcessed` in `RuleResolver` are unused

### 4. Rule admin UI

- Entry: `etc/adminhtml/routes.xml` front name `category_metatag_generation`, `Controller/Adminhtml/Rule/` (`Listing`, `Create`, `Edit`, `Save`, `Delete`, `Validate`); `view/adminhtml/ui_component/category_form.xml` adds a "Create new rule" button (opens the create form in a new window) and the rule listing to the category SEO fieldset
- Logic:
  - listing filters by `category_id` and `store_id` (store 0 when absent) passed from the category form
  - rule form UI component `category_metatag_generation_rule_form`; conditions rendered by `Block/Rule/Fieldset/Conditions.php` (legacy rule widget inside `htmlContent`)
  - `Validate` always returns no error; `Save` uses `loadPost()` on `rule` data, redirects to create on any exception
- Gotchas:
  - controllers do not override `ADMIN_RESOURCE`; `Delete` extends `AbstractAction`, changes state on GET from a plain grid link
  - the form data provider loads all rules, not only the requested one

## Dead code

- `view/adminhtml/templates/rule/conditions.phtml`: no reference found in PHP/XML of `vendor/creativestyle` or `app/code`; it also uses an undefined `$fieldId`
- `RuleResolver::$appliedRule`, `$rulesWereProcessed` (unused static properties)

## Known inaccuracies

- `etc/module.xml` misses the Magento modules listed under Depends on
- no `etc/db_schema_whitelist.json` for the declarative schema
- `sort_order` column comment is "Category id"; form label "Employee Information" in the rule form
- `Edit` concatenates the rule name into the translated phrase

## Tests

- `Test/Integration/Model/CategoryTest.php`: config patterns with `{{category_name}}` vs filled category fields
- `Test/Integration/Controller/RuleBasedMetaTagsTest.php`: rendered meta title/description for filter params matching rules
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-seo-category-metatag-generation/Test/` (run as in `mgs-cli`)
- Not covered: admin controllers and UI, store-view filtering of rules, og keys, `filter_values`
