# PhoneBox: turn an old Android phone into a panel for your computer

PhoneBox is a free, open-source app by ersinkoc, under the MIT license. Official page: **https://github.com/ersinkoc/phonebox**

**We have not tried PhoneBox ourselves.** These steps come from its official instructions, read on 30 November 2026 (version 0.10.3). Check the official page before you install, because the app changes often. You can also [try the live demo in your browser](https://ersinkoc.github.io/phonebox/), with nothing to install.

## Before you start

- **Phone:** Android 5 or later. Android 6 or later is recommended. There is an experimental iPhone version, but it has to be built from source and does not have every feature.
- **Computer:** Windows 10 or 11 (Windows 11 only on ARM), macOS or Linux. A few versions of Linux, such as Alpine, are not supported.
- **Connection:** Wi-Fi, or a USB cable that carries data. The screen stays on, so keep the phone plugged into a charger.
- **Your own computer:** a work or school computer may block PhoneBox. Ask its administrator first.
- **Security warnings:** the Windows app is not code-signed yet, so Windows or your antivirus may warn about it or block it. The Windows setup script also removes the "downloaded from the internet" mark from the app's files, and Windows uses that mark for some of its safety checks. Do not turn off your antivirus or Smart App Control to install PhoneBox. If it is blocked and you are not sure why, stop there.

## 1. Install PhoneBox on your computer

The install line downloads a script and runs it straight away. Read it first: [Windows script](https://github.com/ersinkoc/phonebox/blob/main/setup.ps1) or [Mac and Linux script](https://github.com/ersinkoc/phonebox/blob/main/setup.sh). It checks that the app download matches the checksum published with the release. This shows that the two match. It does not prove that the app is safe.

**Windows:** open PowerShell normally, not as an administrator, and paste:

```powershell
irm https://raw.githubusercontent.com/ersinkoc/phonebox/main/setup.ps1 | iex
```

**Mac or Linux:** open Terminal and paste this, without `sudo`:

```sh
curl -fsSL https://raw.githubusercontent.com/ersinkoc/phonebox/main/setup.sh | bash
```

Setup may offer to install missing tools and asks if PhoneBox should start when you log in. If you plan to use Wi-Fi, skip the step that installs the phone app over USB.

When it finishes, open `http://127.0.0.1:8765` in a browser on that computer. This is the PhoneBox settings page.

## 2. Connect your phone

### Option A: Wi-Fi (no USB debugging)

Use a home network you trust. The phone and the computer must be on the same network.

1. On the settings page, go to **General → Wi-Fi & Tailscale**.
2. Turn on **Let the phone connect without the USB cable**. Click **Save**, then **Restart to apply**.
3. If Windows Firewall asks, allow **Private networks** only.
4. Click **Pair a phone over Wi-Fi**. Scan the QR code that downloads the phone app, then install it. The app is not in an app store, so Android may ask you to allow the install. If you change that setting, change it back afterwards.
5. Scan the pairing QR code with the phone camera. Open the link and tap **Open in PhoneBox**.
6. Check that the phone and the computer show the same code, then confirm it. The pairing QR code works once and lasts five minutes.

### Option B: USB cable

USB debugging gives a computer you allow control over the phone. Only allow a computer you own and trust.

1. On the phone, open **Settings → About phone** and tap **Build number** seven times. Menu names vary by phone. Xiaomi, Redmi and POCO phones need [extra steps](https://github.com/ersinkoc/phonebox/blob/main/docs/SETUP.md#2-connect-the-phone).
2. Open **Developer options** and turn on **USB debugging**.
3. Connect the cable. When the phone asks, allow USB debugging.
4. On the settings page, choose **General → Install the phone app**, unless setup has already installed it.

If you stop using PhoneBox, choose **Revoke USB debugging authorisations** in Developer options, then turn USB debugging off.

## 3. Build your panel

1. On the settings page, open **Pages** and choose a template, such as **System**, **Music** or **Shortcuts**.
2. Drag the widgets where you want them and change their size. Use **Live preview** to check the page, then click **Save**.
3. Add your own buttons for apps, websites or keyboard shortcuts.
4. To show your calendar, add its ICS link under **General**, then add the **Agenda** widget. A private ICS link can let anyone who has it see your calendar, so do not share it.

Some widgets need extra tools, and what works depends on your computer. See [what works where](https://github.com/ersinkoc/phonebox/blob/main/docs/SETUP.md#what-works-where).

## 4. Add Claude (optional)

**To see how much of your Claude limit is left:** install the Claude Code command-line tool, run `claude` and sign in. Then add an **AI quotas** widget. Signing in to the Claude desktop app is not enough.

**To answer Claude Code permission prompts on your phone:**

1. Go to **General → Claude Code permission prompts** and turn them on.
2. Click **Install hook**. This changes your Claude Code settings file and saves a backup beside it.
3. Read the full request before you tap **Allow**. It can let Claude run a command or change a file. If you are not sure, tap **Deny**.

If the phone is not connected, or you do not answer in time, Claude Code asks in the terminal as usual. To turn this off, click **Remove hook**. Do this before you uninstall PhoneBox.

## Privacy

PhoneBox says it has no accounts, analytics or servers of its own. Some features use outside services, such as weather, Claude limits and GitHub, and the app checks GitHub for updates. The [privacy policy](https://github.com/ersinkoc/phonebox/blob/main/PRIVACY.md) lists its connections. PhoneBox does not review community add-ons. They can do what your account can do on the computer, so check any add-on before you install it.

## Uninstall or get help

Follow the official [uninstall steps](https://github.com/ersinkoc/phonebox/blob/main/docs/SETUP.md#uninstall). For other problems, see the [installation guide](https://github.com/ersinkoc/phonebox/blob/main/docs/SETUP.md).

We are not affiliated with PhoneBox.
