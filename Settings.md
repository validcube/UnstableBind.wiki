## Configure SaladBind

### Update Miner Details
* Input: string

This option is pretty much self-explanatory, this option will allow you to reconfigure your Miner Details.

### Discord RPC
* Input: boolean `Enabled/Disabled`

Enabling this will allow SaladBind or other derivatives (like this one!) to share Discord Activity.

## Debug Settings

### Bypass GPU Checks
* Input: boolean `Enabled/Disabled`

If you find SaladBind telling you that your GPU/CPU is not compatible with SaladBind (but you have checked and it is compatible), enable this option, this option will bypass all hardware checks.

### Security protocol
* Input: boolean `SSL/Stratum`
* Added on: `StableBind v1.8.0`

ℹ️ Does not affect Prohashing pools, as of writing (09/12/2022), Prohashing does not currently have SSL pool.

It is highly recommended that you use SSL over Stratum, Stratum sends all messages in plain text to the pool server, and SSL or [Secure Socket Layer](https://en.wikipedia.org/wiki/Secure_Sockets_Layer) sends all messages in encrypted text, thus mitigating the ["man-in-the-middle"](https://en.wikipedia.org/wiki/Man-in-the-middle_attack) attack.