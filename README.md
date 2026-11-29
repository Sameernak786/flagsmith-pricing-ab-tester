# Pro Developer Plan A/B Test

A single-page pricing experiment for the $19/month Pro Developer Plan. Flagsmith assigns a multivariate feature value that changes the CTA's color and wording. The page also tracks real CTA clicks and includes a local traffic simulator.

## Hypothesis

The urgent green CTA (“Start Free Trial Now →”) will generate more free-trial starts than the standard blue CTA (“Subscribe ($19)”). Compare conversion rates for each variant before deciding which experience to keep.

## Flagsmith setup

1. Create a Flagsmith project and copy its **Client-side Environment Key**.
2. In the environment, create a **multivariate feature** named `checkout_button_variant`.
3. Configure two string values, with an even allocation:
   - `blue_standard` — 50% (control, Variant A)
   - `green_urgent` — 50% (treatment, Variant B)
4. In `index.html`, replace `YOUR_FLAGSMITH_ENVIRONMENT_KEY` with the environment key.
5. The app creates a random `user_<number>` identity each time the page loads. The SDK reads `checkout_button_variant` and updates the CTA when Flagsmith returns its assignment.

When a visitor clicks the CTA, the page logs a `trial_start_clicked` conversion event with the current identity and variant to the browser console and updates its on-page counter. Flagsmith flag-evaluation analytics are enabled; the click event itself is logged locally by this demo. The confirmation records a click, not an actual subscription.

## Run locally

Open `index.html` in a browser, or serve the folder using any local static web server. The Flagsmith CDN and a valid environment key are required for live flag assignments and flag-evaluation analytics. Without them, the page displays the blue control variant.

## Simulate traffic

Click **Simulate 20 Users** to generate 20 randomized local impressions and conversion outcomes. The page updates the impression and conversion counters and writes each simulated assignment to the browser console. This helper is local-only: it does not create Flagsmith identities or send simulated events to Flagsmith. Use the browser console to inspect the sample and reload the page to reset the counters and identity.
