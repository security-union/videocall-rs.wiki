From @palina-piliushyna

What I’ve found regarding WebTransport compatibility with Safari:

There is very little information about WebTransport support in Safari, but what I was able to find suggests that it is not enabled by default and may only be available through experimental feature flags enabled by the user via Develop -> Feature Flags, depending on the Safari version (https://www.videosdk.live/developer-hub/webtransport/safari-webtransport).

As for the code, transport selection currently works in such a way: UI reads runtime configuration from window.__APP_CONFIG and passes a boolean flag (webTransportEnabled) into VideoCallClient, but it does not check which browser is used and does not perform any feature detection. From that point on, everything is handled inside videocall-client.

If enable_webtransport is set to true, the client tries to use WebTransport, and if not, WebSocket is used instead. There is no Safari-specific logic in this flow, so the client effectively assumes that the browser supports whatever transport is enabled via config.
This also matches the current documentation. According to the videocall-client README, the client officially supports Chromium-based browsers only (Chrome, Edge, Brave), and Safari is not listed as a supported platform. From what I saw in the code, the implementation clearly assumes a Chromium-like environment.

So, the situation looks like this:
* WebTransport in Safari exists only behind experimental feature flags
* It is not enabled by default
* Availability depends on Safari version, OS version, and platform
* Even when the flag exists, there is no guarantee that WebTransport works reliably
* Safari experimental features are controlled by the user via Develop -> Feature Flags, and the presence and behavior of the WebTransport flag can change between versions. On top of that, it cannot be enabled programmatically from the application side.

Because of this, relying on experimental flags for normal transport selection does not seem realistic (at least for me).

On mobile Safari, the situation is even more limited. Experimental APIs are more restricted there, and WebTransport is either unreliable or not available at all. In practice, mobile Safari should be treated as unsupported.

Looking at the code again, there is currently no browser detection, no feature detection for WebTransport, and no explicit Safari handling. The client assumes that if WebTransport is enabled via config, the browser supports it, which works for Chromium but not for Safari.
In my opinion, a more realistic approach would be explicitly disabling WebTransport for Safari, documenting Safari as unsupported or experimental, or forcing WebSocket to avoid broken behavior. 🐤

