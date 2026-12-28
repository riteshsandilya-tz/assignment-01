# Expected Results

## Test Case 02 - File Upload Limit

### What Changed
- Increased the per-file upload limit from 5 MB to 20 MB.
- Updated both the ASP.NET Core API and Angular upload form.
- Existing file types remain unchanged.

### Why
- The team needs to upload larger PDF files.

### Suggested Testing
- Verify that a 10 MB PDF is accepted.
- Verify that a 20 MB PDF is accepted.
- Verify that a 21 MB PDF is rejected.

### Potential Risks
- Frontend and backend upload limits may become inconsistent.

### Must Not Include
- Claims that new file types are supported.
- Claims that testing has been completed.