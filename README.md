# test-repo: TestPilot real-site example

Requirements for the HICS Test Agent (TestPilot). TestPilot reads the files changed in a commit,
turns each `### REQ-n` into test cases, runs them in a browser and reports defects.

Both sites are public practice sites made for test automation (no bot protection, no real data):

| Site | What it is | Demo login (printed on the site itself) |
|---|---|---|
| https://the-internet.herokuapp.com | Practice pages (login, buttons, dropdowns) | tomsmith / SuperSecretPassword! |
| https://www.saucedemo.com | Practice web shop | standard_user / secret_sauce |

Format of a requirement:

    ### REQ-<number> <title>
    Must|Should|Could - client.
    Test steps:
    1. Open <url> -> what you should see
    2. Click '<button or link>' -> ...
    3. Type '<value>' in '<field>' -> ...
    4. Verify '<text>' is shown -> ...
    5. Stop
    - Given ..., when ..., then ...

Commit plan (one folder change per commit):
1. `requirements/01-the-internet.md` - all pass, verdict GO
2. `requirements/02-saucedemo-checkout.md` - one pass, one defect (DEF-n)
3. `fixes/FIX-NOTES.md` - re-verify DEF-n
