# Izy Connect

An offline-first Android companion for MTN users. Version 2 adds a redesigned dashboard, automatic daily mobile-data usage readings through Android Usage Access, configurable daily data limits, and 50%, 80%, and 100% usage notifications.

## Permissions and privacy
- Usage Access is an Android special app access that the user must enable manually before device-wide mobile data totals can be displayed.
- Notifications permission is requested for data-limit alerts.
- Airtime and data balance notes are stored locally on the device.
- No account credentials are collected and no data is sent to a server.

Usage totals are Android system estimates and may differ from MTN's billing counter. Background alerts are checked periodically by Android WorkManager (minimum 15-minute interval; delivery can be delayed by battery restrictions).
