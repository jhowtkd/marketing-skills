# Janitor PR: Remove unused pytest imports

## Summary
Cleanup PR to remove unused "import pytest" statements from test files.

## Changes
- **test_vm_webapp_api_v2.py**: Removed unused `import pytest`
- **test_vm_webapp_onboarding_personalization.py**: Removed unused `import pytest`

## Rationale
These test files use standard Python `assert` statements and don't utilize any pytest-specific features (decorators, fixtures, or assertions). The unused imports were identified via static analysis.

## Verification
- [x] All 18 affected tests pass after cleanup
- [x] No functional changes
- [x] 3 lines removed (net negative code)

## Risk Assessment
**Low** - This is a non-functional change that only removes unused import statements. No code logic was modified.
