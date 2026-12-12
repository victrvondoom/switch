# Show the send time on each chat message

[Open comparison](https://github.com/sandbox-quantum/switch/compare/main...victrvondoom:fix/2706-chat-message-timestamps?expand=1)

Closes #2706.

The timeline showed a time on some group dividers, but there was no way to read when an individual message was sent. Web and Console share this timeline. It now renders the server’s send time as a visible local date and time for people, agents, and kickoff messages, including agent replies that share one sender heading. Unconfirmed sends still have no send time, and an invalid timestamp no longer breaks a paged timeline.

**Verified:** Both new regressions fail without the fix; 39 timeline and activity-row tests pass. The gateway production build passes. A Chromium replay of the actual shared component showed 0 → 3 timestamps in the same conversation and no horizontal overflow at 350 px. This is a synthetic replay, not a recording of the full Electron or Cloud app. The broader gateway suite is not green in this environment.

![Before and after: the same three messages gain timestamps of 10:02, 10:04, and 10:07 UTC on December 10.](https://raw.githubusercontent.com/victrvondoom/switch/9c243df73968dda48415aa5a7b1a799d2c747dd5/demo-media/switch-2706-timestamps.png)