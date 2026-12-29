# Android emulator on GitHub Actions

Boots an Android emulator on a public-repo runner with KVM enabled, then runs one `adb` command
that proves the guest is actually running, not just that the job finished green.

Run it by hand: Actions → android-emulator → Run workflow.

No secrets, no keys, nothing private in this repository.
