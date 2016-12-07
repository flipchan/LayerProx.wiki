[doc folder in git](https://github.com/flipchan/LayerProx/tree/master/documentation/service)


run pwd to get the current directory, configure the layerprox and layerprox.service and set the current directory


`scp layerprox /etc/init.d/layerprox`

create pid file:

`echo ' ' > /run/layerprox.pid`

`scp layerprox.service /lib/systemd/system/layerprox.service`

run it:
`service layerprox start`