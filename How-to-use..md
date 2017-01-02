* you need to compile from source by yourself. please follow below step to do it.

    > # git clone https://github.com/cachefiles/relaydns relaydns
    > # cd relaydns && git submodule init && git submodule update
    > # make

if no error, the generate the txrelay.exe 
* then you can run it now

    > # ./txrelay.exe -f dnstxrelay.conf -c p.yiz.me 

* the config file dnstxrelay.conf, you need to edit it first to fit your use.
