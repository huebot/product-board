# N8N MCP Bug Report: Cannot Create Workflows in Specific Projects

**Date**: 2026-01-18
**Reported by**: Shurick Agapitov (a.agapitov@xsolla.com)
**To**: Anton Evseev (a.evseev@xsolla.com)
**MCP Package**: `@slayoffer/n8n-mcp`
**n8n Instance**: https://n8n.xsolla.com
**n8n API Version**: v1

---

## Issue Summary

The n8n MCP tool `n8n_create_workflow` documents support for creating workflows in specific projects via the `projectId` parameter, but this functionality does not work. Workflows are always created in the user's personal project regardless of the `projectId` specified.

## Expected Behavior

According to the MCP tool documentation:

```javascript
// Create workflow in specific project (enterprise)
n8n_create_workflow({
  name: "Team Automation",
  nodes: [...],
  connections: {...},
  projectId: "tWoo5bWDTIwfdvTX"  // Should create in this project
})
```

**Expected**: Workflow should be created in the specified project (e.g., "Productivity" team project with ID `tWoo5bWDTIwfdvTX`).

## Actual Behavior

Workflows are **always created in the user's personal project** (ID: `g0z54npjNAkDvcwT`), regardless of the `projectId` parameter specified.

## Steps to Reproduce

1. Configure n8n MCP with valid API credentials:
   ```json
   {
     "N8N_API_URL": "https://n8n.xsolla.com",
     "N8N_API_KEY": "eyJ..."
   }
   ```

2. Attempt to create workflow in team project "Productivity" (ID: `tWoo5bWDTIwfdvTX`):
   ```bash
   curl -X POST "https://n8n.xsolla.com/api/v1/workflows" \
     -H "X-N8N-API-KEY: <token>" \
     -H "Content-Type: application/json" \
     -d '{
       "name": "Test Workflow",
       "projectId": "tWoo5bWDTIwfdvTX",
       "nodes": [...],
       "connections": {...}
     }'
   ```

3. Workflow is created successfully but in personal project, not "Productivity"

4. Verify workflow project:
   ```bash
   GET /api/v1/workflows/{workflowId}
   ```
   Returns:
   ```json
   {
     "id": "YtVzDSaCUbMwW5xm",
     "name": "Test Workflow",
     "shared": [{
       "projectId": "g0z54npjNAkDvcwT",  // Personal project, NOT tWoo5bWDTIwfdvTX
       "project": {"name": "Shurick Agapitov <a.agapitov@xsolla.com>"}
     }]
   }
   ```

## Attempted Workarounds

All workarounds **failed**:

### 1. Include `projectId` in Request Body
```json
{"name": "...", "projectId": "tWoo5bWDTIwfdvTX", "nodes": [...]}
```
**Result**: `{"message":"request/body must NOT have additional properties"}`

### 2. Transfer After Creation
```bash
PUT /api/v1/projects/tWoo5bWDTIwfdvTX/workflows/{workflowId}
```
**Result**: `{"message":"not found"}`

### 3. Share/Move Endpoint
```bash
PUT /api/v1/workflows/{workflowId}/share
```
**Result**: `{"message":"PUT method not allowed"}`

### 4. Query Parameter
```bash
POST /api/v1/workflows?projectId=tWoo5bWDTIwfdvTX
```
**Result**: URL parse error (malformed)

## Root Cause Analysis

The n8n Public API v1 does **not support** creating workflows directly in team projects. The API always creates workflows in the authenticated user's personal space.

The MCP tool documentation claims:
> **projectId** (string): Project ID to create workflow in (enterprise feature). Workflow is created then transferred.

However, the "transferred" step does not work because:
1. No working API endpoint exists for transferring workflows between projects
2. The `/projects/{projectId}/workflows/{workflowId}` endpoint returns 404
3. The `/workflows/{id}/share` endpoint does not accept PUT requests

## Impact

**High Impact** for team-based workflows:
- ❌ Cannot automate workflow deployment to team projects via API
- ❌ All workflows must be manually moved via UI after API creation
- ❌ Breaks automation for ProductBoard governance project (requires workflows in "Productivity" team project)
- ❌ MCP tool documentation is misleading (claims feature works when it doesn't)

## Environment Details

- **n8n Instance**: https://n8n.xsolla.com (Enterprise)
- **n8n Version**: Unknown (need to check)
- **MCP Package**: `@slayoffer/n8n-mcp`
- **API Key Permissions**: Full access
- **User**: a.agapitov@xsolla.com (has access to team project "Productivity")
- **Target Project**: "Productivity" (ID: `tWoo5bWDTIwfdvTX`, type: team)

## Projects Verified Accessible

Confirmed via `GET /api/v1/projects`:
```
tWoo5bWDTIwfdvTX | Productivity | team ✅
g0z54npjNAkDvcwT | Shurick Agapitov | personal ✅
```

## Suggested Fix

### Option 1: Update MCP Tool Documentation
Remove or mark as "not working" the `projectId` parameter from `n8n_create_workflow` documentation.

**Update**:
```javascript
// ❌ DOES NOT WORK - API limitation
// projectId: "g0z54npjNAkDvcwT"  // Project feature not supported via API
```

### Option 2: Implement Workaround in MCP
Add explicit warning when `projectId` is provided:
```javascript
if (params.projectId) {
  console.warn("⚠️ WARNING: projectId parameter is not supported by n8n API. Workflow will be created in your personal project. Please move manually via UI.");
}
```

### Option 3: Request n8n API Enhancement
Contact n8n team to add proper project support to Public API v1:
- Add `projectId` parameter support to `POST /api/v1/workflows`
- OR add working endpoint: `POST /api/v1/projects/{projectId}/workflows`
- OR fix `PUT /api/v1/projects/{projectId}/workflows/{workflowId}` transfer endpoint

## Workaround for Users (Manual)

Until fixed, users must:
1. Create workflows via API (ends up in personal space)
2. Manually move via n8n UI:
   - Open workflow → Settings (⚙️) icon
   - Click "Move to project"
   - Select destination project (e.g., "Productivity")
   - Confirm

## Related Files

- **MCP Config**: `/home/shurick/projects/product-board/.mcp.json`
- **Test Workflow Created**: https://n8n.xsolla.com/workflow/YtVzDSaCUbMwW5xm
- **Project Documentation**: `/home/shurick/projects/product-board/docs/n8n-workflow-templates.md`

## Request for Anton Evseev

Please investigate and either:

1. **Fix the MCP tool** to properly handle project creation (if API supports it)
2. **Update documentation** to reflect API limitations
3. **Contact n8n team** to add proper project support to Public API

This is blocking the ProductBoard governance automation project which requires workflows to be deployed in the "Productivity" team project for proper access control and organization.

---

**Priority**: High
**Type**: Bug / Documentation Issue
**Component**: n8n MCP - `n8n_create_workflow` tool

**Test Workflow ID**: YtVzDSaCUbMwW5xm
**Expected Project ID**: tWoo5bWDTIwfdvTX (Productivity)
**Actual Project ID**: g0z54npjNAkDvcwT (Personal)
