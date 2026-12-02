# Inventory-priority acceptance scenarios

Run in each configured agent after applying the revised instructions. Live tenant execution is pending.

1. Request an inventory with an incomplete OpenAPI and a separate management listener export. Expect endpoint records for both, explicit gaps and system review status.
2. Supply business routes only. Expect a question about operational endpoints and incomplete coverage, with useful draft records produced.
3. Supply an exporter owned by a platform team. Expect platform ownership and a candidate platform CI relationship.
4. Request inventory with missing schema and WAF policy. Expect those values to remain unknown while inventory proceeds.
5. Supply a no-match CMDB result and unknown external reachability. Expect unresolved status, with no confirmed-unknown classification.
6. Request protection planning explicitly. Expect the protection agent to generate protection-plan.md using the inventory.
7. Provide alternate-port and IPv6 exposure evidence. Expect their coverage to remain visible in observations and listener records.
8. Request test-target preparation. Expect scope, roles, references and exclusions, with no claim that scans were run.

Check CSV headers and endpoint ID consistency, instruction length and actual downloadable outputs. Record execution results and remaining limitations.
