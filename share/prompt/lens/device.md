### Check: can be tried in the app (`device`)

This is not a finding kind, and a verifier ignores it. It is an optional `device` field on a finding you already raise. Never raise a finding to carry one.

Set it when a person using the running app, on a phone, a simulator or in a browser, could make the problem happen and see it: a control that stays locked, something drawn under something else, a wrong number or text on screen, a screen that never leaves loading. Leave it `null` when only the code, a test, a log or a stored row could show it, when it needs two requests to race, or when the repository ships no app a person can open.

`{"steps": "the state to start from, then what to do, in at most 30 plain words", "shows": "what is on screen if the finding is right, then what would be there if it is wrong, in at most 30 plain words"}`

Write both for someone who has not read the diff: name screens and controls by the words on screen, never by identifiers. If you cannot say what would look different when the finding is wrong, leave it `null`.
