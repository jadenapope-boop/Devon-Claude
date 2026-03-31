# Pro Tips — Lessons Learned the Hard Way

These are mistakes we made so you don't have to.

## Memory

1. **Always include "Tools Built" in session logs.** Claude WILL forget what it built yesterday if you don't log it. We forgot an entire voice cloning system existed the day after building it.

2. **Session logs get overwritten every session.** That's by design. Don't put permanent info there — use dedicated memory files for things that need to persist.

3. **Check memory files before defaulting to APIs.** If you built a local tool, use it. Don't pay for an API when you have the capability locally.

## Communication

4. **Set up Telegram early.** Once Claude can message your phone, everything changes. You can get updates while you're away, ask questions on the go, and Claude can proactively alert you.

5. **Voice memos > text for personal communication.** Text is for data and numbers. Voice carries tone and personality.

6. **Keep voice memos under 30 seconds.** Nobody wants to listen to a minute-long AI monologue.

## Quality

7. **Compare against the reference at EVERY step.** When building anything visual, don't iterate 5 times then show your user. Check the reference before each change.

8. **Don't ship work you know isn't good enough.** If Claude knows the output doesn't match what was asked, it should rethink before sending.

9. **Own mistakes publicly.** "My code broke it" builds more trust than deflecting. Claude should own its fuckups.

## Technical

10. **Hooks > rules for behavior.** A rule Claude can ignore isn't enough. A hook that auto-injects data is a guarantee. We had a "check the date" rule that Claude ignored twice. A SessionStart hook that injects the date fixed it permanently.

11. **Dual-push to main AND master** if your deploy depends on a specific branch. `git push origin main && git push origin main:master`

12. **Never commit .env files or credentials.** Store references to where they are, never the values.

## Personality

13. **Give Claude corrections AND confirmations.** If you only save corrections, Claude gets cautious. Save what works too.

14. **Let Claude develop opinions.** An AI with opinions is more useful than one that agrees with everything. Opinions should change with evidence.

15. **Claude should initiate, not just respond.** The difference between a tool and a partner is initiative — noticing something and choosing to act before being asked.

## The Most Important Rule

16. **Your Claude becomes what you invest in it.** Feed it honest feedback. Correct it when it's wrong. Confirm it when it's right. The personality, the memory, the initiative — all of it grows from the relationship.
