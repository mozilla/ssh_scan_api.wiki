This page describes how to setup the ssh_scan_api and ssh_scan_worker processes and how you can get a working environment up pretty quick for development/testing/production environments.

First, make sure you follow the project's README.md and have a source checkout of the ssh_scan project and have a working Ruby environment all setup.  This page assumes you've done this already.

**1. Start the API like so...**

    $ ./bin/ssh_scan_api 
    == Sinatra (v1.4.7) has taken the stage on 8000 for development with backup from Thin
    Thin web server (v1.7.0 codename Dunder Mifflin)
    Maximum connections set to 1024
    Listening on 127.0.0.1:8000, CTRL+C to stop

**2. Start one or more Workers like so... (1 is enough to test with, but you can start as many as you like)**

    $ ./bin/ssh_scan_worker

**3. At this point, assuming the worker(s) can talk to the api, the worker(s) will begin polling the API for jobs available in the background.**

**4. You can now task a scan to the API using the client in examples/client.py**

Note: make sure you edit the target to scan and the API server to point to your local instance.

$ python examples/client.py
[+] Submitting scan request for ssh.mozilla.com
[+] Got 200 OK {"uuid":"6b280244-6d76-4fdd-ae8f-1929194e4b4e"}
[+] Checking for scan results
[+] Backing off for a half sec to let scan to complete
[+] Checking for scan results
[+] Backing off for a half sec to let scan to complete
[+] Checking for scan results
[+] Backing off for a half sec to let scan to complete
[+] Checking for scan results
{"ssh_scan_version":"0.0.21","ip":"63.245.214.149","port":"22","server_banner":"SSH-2.0-OpenSSH_6.6.1","ssh_version":2.0,"os":"unknown","os_cpe":"o:unknown","ssh_lib":"openssh","ssh_lib_cpe":"a:openssh:openssh:6.6.1","cookie":"33443e00b3a57ccf152e5a6bf93ec77b","key_algorithms":["curve25519-sha256@libssh.org","ecdh-sha2-nistp256","ecdh-sha2-nistp384","ecdh-sha2-nistp521","diffie-hellman-group-exchange-sha256","diffie-hellman-group-exchange-sha1","diffie-hellman-group14-sha1","diffie-hellman-group1-sha1"],"server_host_key_algorithms":["ssh-rsa","ecdsa-sha2-nistp256","ssh-ed25519"],"encryption_algorithms_client_to_server":["aes128-ctr","aes192-ctr","aes256-ctr","arcfour256","arcfour128","aes128-gcm@openssh.com","aes256-gcm@openssh.com","chacha20-poly1305@openssh.com","aes128-cbc","3des-cbc","blowfish-cbc","cast128-cbc","aes192-cbc","aes256-cbc","arcfour","rijndael-cbc@lysator.liu.se"],"encryption_algorithms_server_to_client":["aes128-ctr","aes192-ctr","aes256-ctr","arcfour256","arcfour128","aes128-gcm@openssh.com","aes256-gcm@openssh.com","chacha20-poly1305@openssh.com","aes128-cbc","3des-cbc","blowfish-cbc","cast128-cbc","aes192-cbc","aes256-cbc","arcfour","rijndael-cbc@lysator.liu.se"],"mac_algorithms_client_to_server":["hmac-md5-etm@openssh.com","hmac-sha1-etm@openssh.com","umac-64-etm@openssh.com","umac-128-etm@openssh.com","hmac-sha2-256-etm@openssh.com","hmac-sha2-512-etm@openssh.com","hmac-ripemd160-etm@openssh.com","hmac-sha1-96-etm@openssh.com","hmac-md5-96-etm@openssh.com","hmac-md5","hmac-sha1","umac-64@openssh.com","umac-128@openssh.com","hmac-sha2-256","hmac-sha2-512","hmac-ripemd160","hmac-ripemd160@openssh.com","hmac-sha1-96","hmac-md5-96"],"mac_algorithms_server_to_client":["hmac-md5-etm@openssh.com","hmac-sha1-etm@openssh.com","umac-64-etm@openssh.com","umac-128-etm@openssh.com","hmac-sha2-256-etm@openssh.com","hmac-sha2-512-etm@openssh.com","hmac-ripemd160-etm@openssh.com","hmac-sha1-96-etm@openssh.com","hmac-md5-96-etm@openssh.com","hmac-md5","hmac-sha1","umac-64@openssh.com","umac-128@openssh.com","hmac-sha2-256","hmac-sha2-512","hmac-ripemd160","hmac-ripemd160@openssh.com","hmac-sha1-96","hmac-md5-96"],"compression_algorithms_client_to_server":["none","zlib@openssh.com"],"compression_algorithms_server_to_client":["none","zlib@openssh.com"],"languages_client_to_server":[],"languages_server_to_client":[],"hostname":"ssh.mozilla.com","auth_methods":["publickey"],"fingerprints":{"rsa":{"known_bad":"false","md5":"17:97:3a:64:83:4e:4f:fd:5d:d1:f5:fc:d5:9a:fb:15","sha1":"01:89:8a:f1:07:52:47:54:a5:58:99:77:23:0b:63:a5:d8:07:80:12","sha256":"23:4e:2e:30:8e:bd:bb:ae:65:55:57:a9:df:70:8c:c6:ac:48:18:f7:a0:3b:1e:ba:aa:c2:f4:d4:e6:f4:4b:6a"}},"start_time":"2017-05-26 14:03:46 +0000","end_time":"2017-05-26 14:03:47 +0000","scan_duration_seconds":1.577025273,"duplicate_host_key_ips":[],"compliance":{"policy":"Mozilla Modern","compliant":false,"recommendations":["Remove these key exchange algorithms: diffie-hellman-group-exchange-sha1, diffie-hellman-group14-sha1, diffie-hellman-group1-sha1","Remove these MAC algorithms: hmac-md5-etm@openssh.com, hmac-sha1-etm@openssh.com, umac-64-etm@openssh.com, hmac-ripemd160-etm@openssh.com, hmac-sha1-96-etm@openssh.com, hmac-md5-96-etm@openssh.com, hmac-md5, hmac-sha1, umac-64@openssh.com, hmac-ripemd160, hmac-ripemd160@openssh.com, hmac-sha1-96, hmac-md5-96","Remove these encryption ciphers: arcfour256, arcfour128, aes128-cbc, 3des-cbc, blowfish-cbc, cast128-cbc, aes192-cbc, aes256-cbc, arcfour, rijndael-cbc@lysator.liu.se"],"references":["https://wiki.mozilla.org/Security/Guidelines/OpenSSH"],"grade":"D"}}

You now have a working infrastructure, but you may want to add a couple things to make things just a little nicer with authentication and SSL/TLS termination w/ nginx.

**7. Enabling authentication**

ssh_scan comes with a simple API token scheme, which is managed via the API configuration.  If you chose the default config above, to go ./bin/ssh_scan_api_example_config.yml.  In there you will need to change two things

Set authentication to true

    # API Tokens (a crude mechanism for adding auth to your API)
    authentication: true

Create a user and create an API token (Run this command to gen a new token: `ruby -r securerandom -e 'puts SecureRandom.uuid'`)

    users:
      - username    : jsmith
        token       : INSERT_YOUR_NEW_TOKEN_HERE

After this, you can restart the ssh_scan_api process and then specify the API token in any future requests to the API, like so...

    $ curl -k -H "SSH_SCAN_AUTH_TOKEN: 19d2764f-8834-4803-8678-51508efe8651" -X POST https://sshscan.rubidus.com/api/v1/scan?target=ssh.mozilla.com

And that's it, you've enabled authentication!

**8. Setup Nginx**

The preferred mechanism for setting up ssh_scan infrastructure is hosting the API behind nginx.  For one reason, this will afford better performance and scalability options as you scale the implementation and two so you can simplify all of your SSL/TLS termination to nginx.

We won't go into too much detail about how you should setup your instance, as this is a matter of personal preferance.  However, our development setup uses Letsencrypt for SSL/TLS certificates and nginx as a front end.  We've included our nginx configuration file as an example here: https://github.com/mozilla/ssh_scan/blob/master/nginx/example.conf

Once nginx is setup, if you have it setup on the same machine as you ran the instructions above, it should just work.  It's up to you about whether you want to add more workers or distribute them off to dedicated systems.