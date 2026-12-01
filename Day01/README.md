# Day 01 — User Accounts

**Releases:** December 1, 2026 · 4 PM GMT (11 AM ET) · [Room: User Accounts](https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91) · [Event page](https://tryhackme.com/adventofcyber26)

**Status:** ✅ Completed — December 1, 2026

## The challenge

A beginner-friendly intro to Windows user accounts, wrapped in the Wareville story: someone's hiding in the machine under an account that shouldn't be there. Learn who's who on the box, how permissions and the event log work on Windows, then find the imposter's account and disable it.

## Walkthrough

The guided room covers, in order:

1. **Who's who** — the accounts on the machine: who the Employee of the Month is, who the new intern is.
2. **Permissions** — which group gives an account full control of a Windows machine.
3. **Event log basics** — which tool shows the record of events on a Windows machine, and which Event ID marks a successful login (the thing you look for when hunting suspicious accounts).
4. **The imposter** — identify the account that doesn't belong and **disable** it.

Ending screen:

> Account disabled. Whoever was hiding in this machine is locked out… for now.
>
> ![Account disabled — flag dialog](assets/flag-account-disabled.png)

## Answers / flag

| Question | Answer |
|----------|--------|
| Who is the Employee of the Month? | Vihari |
| Who is the new intern? | Buzz |
| Which **group** gives an account full control of a Windows machine? | Administrators |
| Which tool shows a record of events on a Windows machine? | Event Viewer |
| What Event ID shows a successful login? | 4624 |
| What tells hardware what to do? | Operating system |
| Flag (received after disabling the imposter's account) | `THM{b3tt1_d4ngs_l0ck3d_0ut}` |

## What I learned

- **Administrators** is the group with full control of a Windows machine — anything in it can do anything.
- **Event Viewer** is where you audit who did what; **Event ID 4624** = successful logon, so a burst of 4624s from an account you don't recognize is a classic first indicator.
- The response move here was to **disable** the imposter's account — locked out, but the account (and its history) is still there. The room's "for now" suggests Wareville's story isn't done with this account.
