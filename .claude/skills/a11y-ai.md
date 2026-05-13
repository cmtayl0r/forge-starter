# AI Interface Accessibility Audit

Accessibility audit specifically for AI-powered interface patterns.

## AI-specific patterns to check

### Streaming responses
- AI response container uses aria-live="polite" — NOT aria-assertive (assertive interrupts on every token, creating noise)
- When streaming completes, a status announcement is made ("Response complete")
- User can interrupt/stop streaming via keyboard as well as mouse

### Loading and thinking states
- AI loading state has a meaningful text description, not just a visual spinner
- Loading announcement made via role="status" or aria-live="polite"
- Example: `<div role="status" aria-live="polite">AI is generating a response...</div>`
- NOT: `<div class="spinner" aria-hidden="true" />`
- Loading state includes a way to cancel the operation via keyboard

### Voice input
- If voice input is present, it does not conflict with screen reader announcements
- Visual indicator of listening/processing state (waveform etc.) has a text equivalent announced via aria-live
- Fallback text input always available when voice is present
- Test: enable VoiceOver, then enable voice input — do they interfere?

### Confidence indicators and uncertainty
- Confidence levels not communicated by colour alone — text label required
- "High confidence", "Low confidence" readable by screen reader
- Not: a green/yellow/red dot with no text alternative

### AI-generated content navigation
- Long AI responses are navigable by keyboard (headings, lists, code blocks)
- Code blocks in AI responses: announce language where known, keyboard copy available
- If response contains interactive elements (buttons, links), they are focusable and in logical tab order
- AI responses do not trap keyboard focus

### Chat history and conversation
- Each message identified as user or AI by screen reader ("You said:" / "Assistant:")
- New message addition announced — not silently appended
- Conversation history navigable by keyboard
- Clear way to return to input field from anywhere in conversation

### Error states and fallbacks
- AI unavailable state has a clear text message, not just a changed UI state
- Fallback non-AI path clearly signposted
- Error messages describe what went wrong and what to do next — not just "Something went wrong"

## Output format
```
AI Accessibility Audit
======================
Feature: [name]

PASS ✅
- [pattern] — [how it's correctly implemented]

FAIL ❌
- [pattern] — [specific issue] — Fix: [specific fix]

NEEDS MANUAL TESTING ⚠️
- Voice + screen reader conflict — test with VoiceOver + voice input simultaneously
- Streaming experience — listen to VoiceOver announcements during generation

Summary: [N] pass, [N] fail, [N] needs manual testing
```
