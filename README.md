# Matomo vs. Adblockers: Avoiding Generic Blocklist Rules

Popular blocklists (such as EasyPrivacy) don't block *your* server. They block **generic patterns** that every default Matomo installation produces: the file names `matomo.js` and `matomo.php`, the `?action_name=` query string, and Beacon API requests. A self-hosted Matomo instance on its own domain gets caught by those patterns even though it's first-party and (if you ask for consent) respects your visitors.

This guide shows how to stop matching those patterns. It takes about **10 minutes**, and only **2 steps are required**.

> **Not a way around opt-outs.** This only avoids *false positives* from generic rules. Track visitors only after they consent, and respect anyone who blocks tracking on purpose. See [Step 3](#step-3--ask-for-consent-recommended).

## The steps

| Step | What | Needed? | Time |
|------|------|---------|------|
| [1](#step-1--rename-the-tracking-endpoints) | Rename `matomo.js` / `matomo.php` | **Required** | 3 min |
| [2](#step-2--use-the-adblocker-friendly-tracking-code) | Use POST requests and disable the Beacon API | **Required** | 2 min |
| [3](#step-3--ask-for-consent-recommended) | Only track after the visitor consents | Recommended | 5 min |
| [4](#step-4--avoid-matomo-in-your-hostname-optional) | Avoid the word "matomo" in your hostname | Optional | — |
| [5](#step-5--verify-optional) | Check that it works | Optional | 3 min |

## Step 1 · Rename the tracking endpoints

*Required.*

Blocklists match the file names `matomo.js` and `matomo.php`. Don't rename the real files (upgrades would overwrite them). Instead, tell your web server to answer to a different name and serve the real file. Pick your own word instead of `collect`, because a name copied from a public guide can end up in a blocklist.

**Apache**: put this `.htaccess` in your Matomo root ([examples/apache/.htaccess](examples/apache/.htaccess)):

```apache
<IfModule mod_rewrite.c>
	RewriteEngine On
	RewriteRule ^collect\.js$  matomo.js  [L]
	RewriteRule ^collect\.php$ matomo.php [L]
</IfModule>
```

**Nginx**: add this to the `server` block of your Matomo site ([examples/nginx/matomo-collect.conf](examples/nginx/matomo-collect.conf)):

```nginx
location = /collect.js  { rewrite ^ /matomo.js  last; }
location = /collect.php { rewrite ^ /matomo.php last; }
```

Check that `https://your-matomo-host/collect.js` now returns the Matomo JavaScript.

## Step 2 · Use the adblocker-friendly tracking code

*Required.*

Two more default behaviours trigger generic rules:

- **Beacon API.** Matomo sends data with the browser's [Beacon API](https://developer.mozilla.org/en-US/docs/Web/API/Beacon_API), and some lists block every "beacon" request (they show as `ping` in Chrome's Network tab). Disable it with `disableAlwaysUseSendBeacon`.
- **Query string.** Some lists block URLs containing `.php?action_name=`. With the default `GET` method, the tracking data is in the URL. Switch to `POST` with `setRequestMethod` and the data moves to the request body.

The full snippet is in [examples/tracking-snippet.html](examples/tracking-snippet.html). Change the three values marked `CHANGE ME` and paste it before `</head>`:

```html
<script>
	var _paq = window._paq = window._paq || [];
	_paq.push(["requireConsent"]);
	_paq.push(["disableAlwaysUseSendBeacon"]);
	_paq.push(["setRequestMethod", "POST"]);
	_paq.push(["enableHeartBeatTimer"]);
	_paq.push(["trackPageView"]);
	_paq.push(["enableLinkTracking"]);

	(function () {
		var u = "https://metrics.example.com/";              // your Matomo URL
		_paq.push(["setTrackerUrl", u + "collect.php"]);     // your endpoint name
		_paq.push(["setSiteId", "1"]);                       // your site ID in Matomo
		var d = document, g = d.createElement("script"), s = d.getElementsByTagName("script")[0];
		g.async = true;
		g.src = u + "collect.js";                            // your endpoint name
		s.parentNode.insertBefore(g, s);
	})();
</script>
```

You can stop here and have a working setup. The snippet includes `requireConsent`, so it sends nothing until you do Step 3.

## Step 3 · Ask for consent (recommended)

*Recommended, and legally required in many places.*

With `requireConsent` in the snippet, Matomo loads but sends **no request** until the visitor agrees. When they accept your banner, call:

```js
_paq.push(["rememberConsentGiven"]);   // consent was given; remember it across page views
```

If they withdraw consent later:

```js
_paq.push(["forgetConsentGiven"]);
```

Note that `rememberConsentGiven` stores the choice in a cookie. If you'd rather not use cookies at all, look at Matomo's cookieless options (`disableCookies`, `requireCookieConsent`) and check what your local regulations require. See Matomo's [consent guide](https://developer.matomo.org/guides/tracking-consent).

## Step 4 · Avoid "matomo" in your hostname (optional)

*Optional, and low impact.*

Blocklists mostly contain big, well-known tracker domains, not personal or company hostnames, so a name like `matomo.yourdomain.com` is usually **not** what gets you blocked. The query string and the file names (Steps 1 and 2) are the real problem. Still, a neutral hostname such as `metrics.` or `stats.` costs nothing if you're setting up a new instance, and avoids any rule that matches the word. Don't migrate an existing instance just for this.

## Step 5 · Verify (optional)

1. Open your site in a browser with an adblocker (for example uBlock Origin with the EasyPrivacy list enabled).
2. Open DevTools → **Network** and filter by your endpoint name (`collect`).
3. Accept the consent banner. You should see `collect.js` loaded and a `collect.php` **POST** request that is not marked as blocked.
4. In Matomo, check **Visitors → Real-time** for your visit.

If something is blocked, the adblocker's logger (in uBlock Origin, the *logger* panel) shows which rule matched, and you can adjust from there.

## Limitations

- **It's a cat-and-mouse game.** Blocklist rules change, and Matomo's defaults change between versions. This guide was written in 2023, so always re-check with Step 5.
- **Users who block on purpose will still block you.** A visitor who adds a custom rule, or uses a browser that blocks all analytics, won't be tracked, and that's their choice.
- **Browser-side tracking is never complete.** If you need numbers that can't be blocked, look at server-side options such as Matomo's [log analytics](https://matomo.org/log-analytics/).

## Credits

- [0x11DFE/Matomo-Anti-Adblock](https://github.com/0x11DFE/Matomo-Anti-Adblock/blob/master/README.md)
- [blog.jonlu.ca: Matomo bypass](https://blog.jonlu.ca/posts/matomo-bypass)

## License

[MIT](LICENSE)
