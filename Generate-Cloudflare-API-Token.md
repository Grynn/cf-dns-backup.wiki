Steps to create Cloudflare API Tokens (you need to do this once per account):

1. Visit https://dash.cloudflare.com/profile/api-tokens 
2. Create token with Zone:DNS:Read permission and access to all zones. See image below:
![cf-create-token](https://user-images.githubusercontent.com/212880/222961720-436a6f37-da96-4d08-9d4c-293d0c8d5648.png)
3. Create ~/.config/cf-dns-backup `echo <token> >> ~/.config/cf-dns-backup` 
4. Check token is correct by running `cf-dns-backup ls` 
