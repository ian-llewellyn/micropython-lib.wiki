# Issues
The Issues tab doesn't exist for forked projects, so here is my list of found issues I might one day do something about:

## `umqtt.robust.MQTTClient`
| Issue Description | What Should Happen | Fixed in Branch
|---|---|---
| `check_msg()` blocks after a `reconnect()` | `check_msg()` should behave the same before and after a `reconnect()` | [fix_umqtt_robust_check_msg_blocking_after_reconnect](https://github.com/ian-llewellyn/micropython-lib/compare/fix_umqtt_robust_check_msg_blocking_after_reconnect)
| `ping()` fails after a `keepalive` timeout | `ping()` should initiate a `reconnect()` when necessary |