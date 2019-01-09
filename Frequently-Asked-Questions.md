## What is Unum?

Unum is a software agent that runs on networking devices such at routers, access points, and hotspots. Unum monitors and manages networked devices, collecting telemetry and securely sending it to the Minim web application.

## What is Minim?

Minim is an IoT platform that enables and secures a better connected home. Minim's web dashboard displays network status, connected devices, bandwidth usage, and more. With the Minim mobile app, users can manage their Unum-enabled devices from anywhere.

Find out more on [the Minim website][1].

## What is Minim Labs?

Minim Labs is our open source program, which is free for anyone to use. The only limitation is in the number of separate networks: 10 per account. Learn more and sign up on the [Minim Labs landing page][2].

## Is Minim Labs free?

Yep. You can have up to 10 separate networks in your account, but otherwise there are no limitations.

## What platforms are supported?

The Unum agent can be built for almost any Linux-based device.

For OpenWrt, several pre-built `.ipk` packages and full OpenWrt images are published for [every release][4]. For a full list of OpenWrt platforms, check the [Pre-built OpenWrt images][4] wiki page.

For Debian (or Raspbian or Ubuntu), `.deb` packages for amd64 and armhf are available for [every release][4]. Additionally, you can try Unum in a Docker container.

## How does Minim work?

The Unum agent runs on network gateways, access points, or hot spots. All traffic and connected devices are inspected for identification and indications of problems and threats in realtime. Telemetry is transmitted securely to Minim servers where it is processed and displayed on the Minim web dashboard or in the Minim mobile application.

## What information does Unum transmit?

Unum collects (and manages) router settings, firewall settings, wireless access point settings, connected devices, and device connection information. This information is securely sent to Minim servers using both client and server TLS certificate authentication and encryption.

## How long does Minim keep data?

Minim keeps per-device connection data for 2 weeks. Aggregate per-device data is kept for 13 months.
* [Privacy Policy][6]
* [Terms of Service][7]

## How do I contact Minim?

[Open an Issue][8] on the Unum SDK GitHub repository, or send an email directly to [labs@minim.co][3]. We look forward to hearing from you!

[1]: https://www.minim.co
[2]: https://my.minim.co/labs
[3]: mailto:labs@minim.co
[4]: https://github.com/MinimSecure/unum-sdk/releases/latest
[5]: https://github.com/MinimSecure/unum-sdk/wiki/Pre-built-OpenWrt-images
[6]: https://www.minim.co/privacy
[7]: https://www.minim.co/terms
[8]: https://github.com/MinimSecure/unum-sdk/issues/new