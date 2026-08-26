# Spring Boot N+1 Query in Order Listing

**Synthetic but realistic example**

This scenario models a common ORM performance regression. It is not a measured production case or recipe verification record.

## Problem

The order-list endpoint returns correct JSON but performs one customer query per order, so response time grows sharply with page size.

## Context

A Spring Data JPA repository pages through orders. Mapping each order to a DTO reads `order.customer.name`; the lazy customer association is not fetched by the page query. A default page of 20 orders therefore produces one order query, one count query, and up to 20 customer queries.

## Task Given to Agent

> Diagnose repeated customer queries for the order-list endpoint. Preserve pagination, response JSON, sort order, and authorization. Remove the repeated-query pattern without globally changing association fetch type, and add a query-count regression check.

## Recipe Used

[Fix a Bug](../../recipes/debugging/fix-a-bug.md), with the query-count assertion treated as the observable reproduction.

## Relevant Evidence

- Response payload is functionally correct.
- SQL capture for a 20-order page shows repeated single-customer selects.
- The DTO mapper accesses the lazy association inside the mapping loop.
- A similar repository method uses an entity graph for a to-one association while preserving pageable count behavior.
- Global eager fetching would affect unrelated order queries and is outside scope.

## Workflow

1. Define the failure as query growth with page cardinality, not merely “endpoint is slow.”
2. Create data with multiple orders and distinct customers; capture statements through the project's supported test instrumentation.
3. Compare query counts for page sizes 1, 5, and 20 to establish linear growth.
4. Trace the first customer access to DTO mapping and verify the association was not loaded by the page query.
5. Add the narrow repository fetch plan used by local conventions, keeping the count query and paging semantics intact.
6. Add a bound on query count and assert response content/order, so a fix cannot pass by dropping customer data.
7. Inspect the diff for a global fetch-type change or broad repository rewrite.

## Verification

| Check | Expected result |
|---|---|
| Query count as page size grows before fix | Customer selects grow with returned orders |
| Query count after targeted fetch plan | Bounded count independent of returned-order count |
| Page metadata and sort order | Unchanged |
| Customer name in each DTO | Present and correct |
| Authorization filter | Still applied |
| Affected repository and endpoint tests | Pass |

Exact query counts depend on the database and instrumentation, so the test should assert a justified upper bound rather than a universal number.

## Result

The proposed repository-specific fetch plan loads the required to-one data for this listing path. It preserves lazy behavior elsewhere and keeps correctness assertions beside the performance regression check.

## Lessons Learned

- Correct output can conceal a query-complexity defect.
- Query count must be interpreted with ORM count queries and batching behavior in mind.
- Global eager loading is a broad side effect, not a minimal N+1 fix.
