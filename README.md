# Accounting Sales Tax and GST — Laravel Go

> Owns registrations/nexus, destination/origin context, taxable bases, liabilities, adjustments, return periods, and calculation records without coupling to an application or provider SDK. Use `CreateSalesTaxRecord`, `ActivateSalesTaxRecord`, `CloseSalesTaxRecord`, and `SalesTaxRecordQuery` as the public boundary.

[Product reference](https://github.com/liberusoftware/project-accounting-erp-laravel-filament) · [Boilerplate reference](https://github.com/liberusoftware/project-boilerplate-laravel-filament) · [Liberu Software](https://liberusoftware.com)

## Overview

This repository is the planned Go module for the **Accounting ERP** product. It is intended to provide a reusable Go capability package in the product workspace, with a clear public boundary that can be composed by the product host and reused without depending on host-specific implementation details.

## Planned capability scope

- Owns registrations/nexus, destination/origin context, taxable bases, liabilities, adjustments, return periods, and calculation records without coupling to an application or provider SDK. Use `CreateSalesTaxRecord`, `ActivateSalesTaxRecord`, `CloseSalesTaxRecord`, and `SalesTaxRecordQuery` as the public boundary.

## Integration direction

- Keep domain rules, validation, and capability-specific persistence within this module.
- Expose explicit actions, queries, policies, and integration contracts for the host application.
- Keep tenant and actor context explicit across requests, jobs, and persistence operations.
- Add migrations, API routes, and web delivery only where this capability requires them.
- Keep optional API behavior aligned with Liberu's shared API contract and avoid coupling the module to a particular presentation layer.

## Repository status

This is a public module skeleton. It currently documents the intended capability boundary; implementation code, migrations, tests, and CI have not yet been added. The listed scope describes planned behavior, not shipped functionality.

## Related projects

- [Product application reference](https://github.com/liberusoftware/project-accounting-erp-laravel-filament)
- [Liberu Boilerplate README](https://github.com/liberusoftware/project-boilerplate-laravel-filament/blob/main/README.md)
- [Liberu documentation](https://github.com/liberusoftware/documentation)
