Welcome! This wiki page contains information about the EzLytics Nuget and exceptions that you might run into while implementing the software for yourself. If you are getting any exceptions from your EzLytics functions, this should shed light on what they mean and how to solve them.

### ArgumentException (Error 301)
_"[listener] is an invalid listener name! (Error 301)"_

This occurs when you try to use an invalid listener that is already being used for a different system process. Every time you create a new listener it is checked against a read-only list of invalid listeners. Listeners are human-friendly messages that you can use to describe what's happening, like a `Mouse` listener when the user clicks. Below is the list of listeners that you cannot use.
* `Auto`

### ArgumentException (Error 302)
_"[flag] is an invalid flag name! (Error 302)"_

This occurs when you try to use an invalid flag that is already being used for a different system process. Every time you create a new listener, the flag is checked against a read-only list of invalid flags. These cannot be used because they might cause issues (like if two `program_start` flags were present in one program instance). Below is the list of flags that you cannot use.
* `program_start`
* `program_end`