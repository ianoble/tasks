# Ian's Tasks Repo

This repository has no code. It exists to host personal-assistant routines for
Claude Code sessions (often started from scheduled triggers or the mobile app).
Don't look for source files, and don't commit anything here unless Ian
explicitly asks.

## Check-in routine

When Ian asks to "check in", "run the check-in", or "send the check-in", do this:

1. Using the Google Calendar connector, review his calendar for the next 7 days.
2. Using the Gmail connector, review his inbox: unread messages, plus anything
   important from the last few days.
3. Write a short summary:
   - Upcoming appointments (date, time, location/link, anything to do beforehand)
   - Emails or tasks that need his attention
   - Whether he's caught up on email
4. Deliver the summary as a push notification to his phone, with the full
   check-in text in the notification body. Also post it in the chat.

Rules:
- Do NOT create Gmail drafts and do NOT send email. The check-in is push + chat only.
- If the push-notification tool is unavailable, post the summary in chat and say
  the push could not be sent.
- Keep it brief: this runs a couple of times a week; only include things Ian
  would act on.
