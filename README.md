# PostHog template for Google Tag Manager (web)

A Google Tag Manager custom template that loads the [PostHog JavaScript Web SDK](https://posthog.com/docs/libraries/js) and sends events to PostHog. You do not need a Custom HTML tag.

## Install

In your web container, go to **Templates > Tag Templates > Search Gallery** and search for PostHog.

## What it does

One template, several tag types:

| Tag type | What it does |
| --- | --- |
| Initialize PostHog | Loads `array.js` and calls `posthog.init()` with your project settings |
| Capture event | `posthog.capture(name, properties)` |
| Identify | `posthog.identify(distinctId, setProperties, setOnceProperties)` |
| Alias | `posthog.alias(alias)` |
| Reset | `posthog.reset()` |
| Opt in / Opt out | `posthog.opt_in_capturing()` / `posthog.opt_out_capturing()` |

## Setup

1. Create an **Initialize PostHog** tag. Set your project API key and region, and fire it on **Initialization - All Pages**.
2. Create your event tags. On each one, open **Advanced Settings > Tag Sequencing** and set the Initialize tag as the setup tag.

The Initialize tag reports success only after the SDK loads and initializes. Tag sequencing therefore guarantees the SDK is ready before an event tag runs.

Find your project API key in [your project settings](https://us.posthog.com/settings/project). It starts with `phc_` and is safe to expose in the browser.

## Reverse proxies and self-hosted instances

The template can only inject a script from a URL declared in its permissions. It ships with the two PostHog Cloud asset hosts, so a [reverse proxy](https://posthog.com/docs/advanced/proxy) or self-hosted origin needs one permission added in your container.

To load the SDK through your proxy, with no Custom HTML tag:

1. Open the template in **Templates > Tag Templates**, go to **Permissions > Injects scripts**, and add `https://<your proxy>/static/array.js`.
2. In the Initialize tag, set **Region** to **Custom host**, enter your origin, and keep **Load the SDK** checked.
3. Set **UI host** to the PostHog app for your project, `https://us.posthog.com` or `https://eu.posthog.com`, so toolbar and SDK links point at PostHog rather than at your proxy.

Editing the permission makes the template a local copy, so it stops receiving gallery updates. To stay on the gallery version, load the [PostHog snippet](https://posthog.com/docs/libraries/js) with a Custom HTML tag instead. With **Custom host** selected and no permission for it, the Initialize tag uses the snippet already on the page.

Every other tag type works against any host.

## Sending your own page views

To send `$pageview` from your own data layer event, turn off **Capture pageviews automatically** and fire a Capture event tag named `$pageview`. Set **Capture page leave** to **Always**: the SDK sends `$pageleave` only alongside automatic page views by default, and bounce rate, session duration, and scroll depth need it.

## Consent

To hold events until a visitor consents, turn on **Start opted out of capturing** in the Initialize tag. Then fire an **Opt in to capturing** tag from your consent banner.

## Contributing

Open an issue or a pull request. If you change `template.tpl`, add a new entry at the top of the `versions` list in `metadata.yaml` with the new commit SHA and a change note. The gallery serves the revision that `metadata.yaml` names.

## License

Apache 2.0, as required for Google Tag Manager gallery templates.
