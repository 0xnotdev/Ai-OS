# Lessons Learned

## FastAPI Path Parameter Binding
**Date:** 2026-06-21
**Issue:** [OpenHands/OpenHands#14920](https://github.com/OpenHands/OpenHands/issues/14920)

1. **What did I learn?** 
   In FastAPI, the path parameter (e.g., `/{id}`) must perfectly match the argument name in the route handler function (e.g., `id: str`). If they do not match, FastAPI silently ignores the path parameter and requires the handler argument as a query parameter (e.g., `?id=xxx`). This leads to unexpected API behaviors and misleading OpenAPI schemas.
2. **What pattern was used?** 
   A simple rename of the route decorator's string path parameter to match the existing handler argument `sandbox_id`.
3. **What architecture decisions were made?** 
   None.
4. **What review comments appeared?** 
   None.
5. **How can I reuse this elsewhere?** 
   When writing or reviewing any FastAPI routes, double-check that the string path variable name correctly maps to the handler's signature. This prevents hard-to-diagnose routing issues.
