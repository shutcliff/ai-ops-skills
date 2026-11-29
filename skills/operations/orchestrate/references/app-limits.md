# App limits

What the Claude desktop app allows in sessions mode, and the one line to send when it blocks the loop. In subagents mode only items 3 and 5 apply.

1. **Starting a session:** only in a turn the user began. That is why every worker session starts at turn-on. A session you didn't foresee (for example, a fresh worker after 3 failed rounds) gets refused; your message is only: `Step N is ready. Say go to start it.`
2. **Messaging a running session:** works from any turn, including wake-ups. That is how a waiting worker gets `Start now.`
3. **Wake-ups:** after many in a row with no message from the user, the app stops waking you. Your last message is only: `Paused by the app at step N. Say go to continue.`
4. **Archived sessions:** they receive nothing. The goal goes to a fresh worker with a full brief.
5. **Summarized chat:** a long run gets summarized. The plan file holds the state; re-read it on every wake-up.

These limits can change with app updates. If the app behaves differently, trust what it does and tell the user once.
