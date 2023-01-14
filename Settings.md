## ⚙️ Configure SaladBind

### Update Miner Details
<details>
<summary>Info</summary>

* Input: string

 <details>
 <summary>Developer Info</summary>

* Reconfigure miner details.

 </details>

</details>

This option is pretty much self-explanatory, this option will allow you to reconfigure your Miner Details.

### Discord RPC
<details>
<summary>Info</summary>

* Input: boolean `Enabled/Disabled`

 <details>
 <summary>Developer Info</summary>

* Allow SaladBind to interface with Discord Rich Presence Client, must have Discord client (excluding web-based client) installed.

 </details>

</details>

Enabling this will allow SaladBind or other derivatives (like this one!) to share Discord Activity.

## 🔥 Debug Settings

### Bypass GPU Checks
<details>
<summary>Info</summary>

* Input: boolean `Enabled/Disabled`

 <details>
 <summary>Developer Info</summary>

* Allow SaladBind completely ignore hardware requirements regardless if it is compatible or not.

 </details>

</details>

If you find SaladBind telling you that your GPU/CPU is not compatible with SaladBind (but you have checked and it is compatible), enable this option, this option will bypass all hardware checks.

### Security protocol
<details>
<summary>Info</summary>

* Input: boolean `SSL/Stratum`
* Added on: `StableBind v1.8.0`

 <details>
 <summary>Developer Info</summary>

* Switch from `pools.json` to `pools-v2.json`, which has SSL pools for NiceHash

 </details>

</details>

ℹ️ Does not affect Prohashing pools, as of writing (09/12/2022), Prohashing does not currently have an SSL pool.

It is highly recommended that you use SSL over Stratum, Stratum sends all messages in plain text to the pool server, and SSL or [Secure Socket Layer](https://en.wikipedia.org/wiki/Secure_Sockets_Layer) sends all messages in encrypted text, thus mitigating the ["man-in-the-middle"](https://en.wikipedia.org/wiki/Man-in-the-middle_attack) attack.

### UnstableBind Branch
<details>
<summary>Info</summary>

* Input: boolean `dev/Vanilla`
* Added on: `StableBind v1.8.0`, `UnstableBind v1.7.9`

 <details>
 <summary>Developer Info</summary>

* Allow SaladBind to switch repository branches.

 </details>

</details>

It is extremely recommended that you use the `Vanilla` branch unless you know what you're doing! Switching to the `dev` branch might break your StableBind installation.

If StableBind broke because of this option, delete the SaladBind Configuration file.

### Overview
<details>
<summary>Info</summary>

* Added on: `StableBind v1.8.0`

 <details>
 <summary>Developer Info</summary>

* Show all SaladBind values. Useful for troubleshooting or adding new settings option.

 </details>

</details>


This option was meant for (internally) testing new values. This option will just display Node.js version (that was used to build SaladBind), SaladBind version, `isDev`, `SecProtocol`, `debugWarnings`, `bypassGPUChecks` and more, Just all the nerds stuff.

![image](https://user-images.githubusercontent.com/93124920/212469005-bf13c082-4922-4985-87a0-f1d6b3527be0.png "Image of Overview as of StableBind v1.8.4")
