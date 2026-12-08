# BidNexus

BidNexus is a multi-tenant B2B procurement and live-auction platform built with ASP.NET Core, EF Core, PostgreSQL, React, and SignalR.

[Browse the v1.0 source](https://github.com/Pranjal91000/BidNexus/tree/release/v1.0) · [Read the full v1.0 overview](https://github.com/Pranjal91000/BidNexus/blob/release/v1.0/README.md)

## How it works

1. An organization defines its procurement requirements and schedules a forward or reverse auction.
2. Vendors participate and submit or revise bids while the auction is open.
3. The server validates bids, saves revisions in PostgreSQL, and broadcasts live updates through SignalR.
4. When the auction closes, the system determines the outcome and generates an auction statement.

## Architecture

- **Backend:** C# and .NET 10 with an ASP.NET Core REST API. Auction rules and bidding logic are separated from persistence and API concerns.
- **Data:** EF Core and PostgreSQL handle transactional bidding and bid revision history. Tenant isolation keeps organizations and vendors scoped to their own data.
- **Frontend:** React and TypeScript provide organization and vendor dashboards. SignalR delivers live updates; the API remains authoritative for auction state and bid validation.
