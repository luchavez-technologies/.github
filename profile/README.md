<p align="center">
  <a href="https://cloud.larakube.app">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
      <img alt="LaraKube: your own apps, on your own cloud." src="./assets/banner-light.svg" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://cloud.larakube.app"><b>Start free</b></a> ·
  <a href="https://docs.larakube.app">Docs</a> ·
  <a href="https://cloud.larakube.app/apps">App store</a> ·
  <a href="https://luchtech.dev">LuchTech</a>
</p>

<br>

<img src="./assets/mark.png" alt="" width="48" align="left">

**We build LaraKube.** Run automation, a password manager, a team wiki and dozens of other apps on a server you own. No terminal, no setup, no monthly bill per app. Swap the subscriptions you pay for with apps you own: automation instead of Zapier, a password manager instead of 1Password, status pages instead of Pingdom.

<br clear="left">

## Three ways to use LaraKube

LaraKube Cloud is for everyone. LaraKube Desktop is for everyone too, and for building your own software. The LaraKube CLI is for developers.

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>☁️ LaraKube Cloud</h3>
      <sub><b>For everyone</b> · Free during beta</sub>
      <p>Pick an app, click Install. LaraKube Cloud sets up the server in your own Google Cloud and keeps it running. All in your browser.</p>
      <p>
        ✓ Servers in your own Google Cloud<br>
        ✓ One click per app<br>
        ✓ Invite your team
      </p>
      <a href="https://cloud.larakube.app"><b>Start free →</b></a>
    </td>
    <td width="33%" valign="top">
      <h3>🖥️ LaraKube Desktop</h3>
      <sub><b>For everyone, and for developers</b> · Free · macOS, Windows, Linux</sub>
      <p>The same app store on your computer, plus your projects if you build software. Live logs, one-click installs and backups.</p>
      <p>
        ✓ Apps and Plex Commons<br>
        ✓ Projects and local development<br>
        ✓ Activity and backups
      </p>
      <a href="https://docs.larakube.app/docs/desktop/get-started"><b>Get LaraKube Desktop →</b></a>
    </td>
    <td width="33%" valign="top">
      <h3>⌨️ LaraKube CLI</h3>
      <sub><b>For developers</b> · Free · Open source</sub>
      <p>Scaffold, run and deploy Laravel on Kubernetes from your terminal. Non-developers can try it, but it's built for people who code.</p>
      <p>
        <code>larakube new</code><br>
        <code>larakube up</code><br>
        <code>larakube cloud:deploy</code>
      </p>
      <a href="https://docs.larakube.app/docs/onboarding/installation"><b>Install the LaraKube CLI →</b></a>
    </td>
  </tr>
</table>

```bash
# macOS (Homebrew)
brew install luchavez-technologies/larakube/larakube

# macOS, Linux and WSL2
curl -fsSL https://docs.larakube.app/install.sh | bash
```

## Three steps. No terminal.

Everything happens in your browser. If you have Google Cloud credits, your server runs on them.

| | |
|:--|:--|
| **1 · Connect your Google Cloud** | Sign in with Google and allow access. LaraKube Cloud sets up a project for you. No keys to download, and you can remove our access any time. |
| **2 · Pick a server** | Choose where it runs and how big. It lives in your own account and is billed by Google, on your credits if you have them. |
| **3 · Install your apps** | Click Install. Each app gets its own web address with HTTPS, ready to use in a few minutes. |

## Your server. Your cloud account. You can always leave.

LaraKube Cloud makes things easier, but nothing depends on it. Leave any time and your apps keep running.

- **Keeps running without us.** Your apps run on a server in your own account. If you leave LaraKube Cloud, they stay up, with your data.
- **We look, we don't touch.** LaraKube Cloud can see your server's health, but changes it only when you install or remove an app.
- **Cut us off in one click.** Remove our access from your Google Cloud at any time. You don't need to ask us.
- **Apps you can trust.** Every app in the store is checked and signed, so what installs is exactly what we tested.

## Repositories

| | |
|:--|:--|
| [**larakube-cli**](https://github.com/luchavez-technologies/larakube-cli) | The LaraKube CLI: scaffold, run and deploy Laravel on Kubernetes. |
| [**larakube-desktop**](https://github.com/luchavez-technologies/larakube-desktop) | LaraKube Desktop, the app store and projects on your computer. ([Downloads](https://github.com/luchavez-technologies/larakube-desktop-releases/releases)) |
| [**larakube-runner**](https://github.com/luchavez-technologies/larakube-runner) | The job image LaraKube Cloud runs for each server operation: one allow-listed LaraKube CLI command, credentials kept out of logs, a signed result. Read exactly what touches your server. |
| [**homebrew-larakube**](https://github.com/luchavez-technologies/homebrew-larakube) | The Homebrew tap for the LaraKube CLI. |
| [**larakube-linux**](https://github.com/luchavez-technologies/larakube-linux) | The Linux image LaraKube Desktop runs on Windows (WSL2). |
| [**larakube-docs**](https://github.com/luchavez-technologies/larakube-docs) | The documentation at [docs.larakube.app](https://docs.larakube.app). |

<br>

<p align="center">
  <b>Stop renting your apps. Own them.</b><br>
  <sub>Start free, with your first month of Team on us.</sub><br><br>
  <a href="https://cloud.larakube.app"><b>Get started on LaraKube Cloud →</b></a>
</p>

<p align="center"><sub>Made in the Philippines by <a href="https://luchtech.dev">LuchTech Web Development Services</a>.</sub></p>
