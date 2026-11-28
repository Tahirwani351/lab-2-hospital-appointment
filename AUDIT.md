# Accessibility Audit — Before and After

Method: Lighthouse run on both pages on 23 Nov 2026, plus a keyboard
check (Tab through the page and form, no mouse).

## Scores

| Category | Before | After |
|---|---:|---:|
| Performance | 98 | 100 |
| Accessibility | 53 | 100 |
| Best Practices | 96 | 96 |
| SEO | 90 | 100 |

## What failed before

- `html` element had no `lang` attribute
- Form elements had no associated labels
- Page had no main landmark
- Select element had no label

## After

No accessibility check failed. The keyboard check passed: Tab moved
through all links and form controls, focus was visible, and the form
submitted and gave a booking reference.
