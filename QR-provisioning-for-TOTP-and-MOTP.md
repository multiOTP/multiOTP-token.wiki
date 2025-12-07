# Mandatory parameters
The QR provisioning uses the standard otpauth:// format, including for motp ([Mobile-OTP](https://motp.sourceforge-net/))
<br />
* **totp**: otpauth://**totp**/Issuer:Username?secret=Base32Secret&digits=6&period=30
* **motp**: otpauth://**motp**/Issuer:Username?secret=Base32Secret&digits=6&period=10
## Optional parameters
If you want to use the push notification support through the [multiOTP open source](https://github.com/multiOTP/multiOTP) project and the [multiOTP push gateway service](https://github.com/multiOTP/multiOTP-gateway-service), for totp or motp tokens, these additional parameters are necessary:
<br />
* **mouid**: the user id (a specific unique ID)
* **mosid**: the server id (a specific unique ID)
* **mogw**: the push gateway service URL