# Pull Request Template

## Summary

Provide a brief overview of the changes in this pull request. Include the purpose of the update and any relevant background or linked issues.

_Example:_  
This PR improves error handling for the user authentication flow.

## Changes Made

List and explain the key changes made in this PR. Mention new features, bug fixes, refactors, or removed code.

- Added retry logic for failed API calls during login
- Refactored `AuthService` for better separation of concerns
- Updated error messages for better clarity
- Removed deprecated token refresh logic

## Testing

Describe how this change was tested.  
Include automated test coverage and any manual testing performed.

- [ ] Unit tests added/updated
- [ ] Integration tested locally
- [ ] Validated in staging environment

### Manual Test Steps:

1. Attempt to log in with valid and invalid credentials
2. Simulate API failure and confirm retry behavior
3. Check UI for appropriate error messages

## Notes (Optional)

Mention any known limitations, dependencies, or follow-up work that might be required.

---

> _Tag reviewers as appropriate and confirm that all CI checks pass before merging._
