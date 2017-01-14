* you need to compile from source by yourself. please follow below step to do it.

    > # git clone https://github.com/cachefiles/dnsfix dnsfix
    > # cd dnsfix && git submodule init && git submodule update
    > # make

if no error, the generate the dnsfix 
* then you can run it now

    > # ./dnsfix -f dnstxrelay.conf -c p.yiz.me 

* the config file dnstxrelay.conf, you need to edit it first to fit your use.
