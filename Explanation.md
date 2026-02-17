## What was the bug?
`Client.request(..., api=True)` did not refresh tokens when `self.oauth2_token` was a `dict`. In that state, the request could be sent without an `Authorization` header.

## Why did it happen?
The refresh condition only handled:
- missing token (`None`/falsy), or
- expired `OAuth2Token` objects.

A non-empty `dict` is truthy and is not an `OAuth2Token`, so it skipped refresh and skipped header generation.

## Why does your fix actually solve it?
The refresh condition now explicitly treats `dict` tokens as invalid and refreshes them before preparing the request. After refresh, `self.oauth2_token` is a valid `OAuth2Token`, so the `Authorization: Bearer ...` header is set consistently.

## What’s one realistic case / edge case your tests still don’t cover?
The tests do not cover a malformed `dict` token shape coming from storage (for example, missing `access_token` key) in combination with concurrent requests. That path could expose race-condition behavior in refresh logic.
