This page describes how to setup your own ssh_scan_api infrastructure using the docker deployment strategy...

**Requirements**

* docker
* docker-compose

**Clone the git repo**

    $ git clone https://github.com/mozilla/ssh_scan_api.git
    $ cd ssh_scan_api

**Stand up the environment**

    $ docker-compose up

**Run a test scan**

    $ python examples/client.py

That's it!  Your API should be listening on http://127.0.0.1:8000 now.  You may choose to throw nginx or something in front of the API to provide TLS termination for a production install, but really that's up to you.  An example of the nginx config we use in production can be found [here](https://github.com/mozilla/ssh_scan_api/blob/master/nginx/example.conf)