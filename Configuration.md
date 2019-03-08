# Configuration

Configuring Shinobu is simple, there are two different section, and only one is mandatory.

## mpd server configuration

Simple, you have two options :

### 1. Using Zeroconf

If Zeroconf is enabled in your mpd server configuration, just tap on the magnifying glass and you should see your server.

![Zeroconf](https://static.whine.fr/images/2019/shinobu-cfg-zeroconf.jpg)

Select it and hit the **Done** button. Now if you server is password protected you may enter it otherwise you can hit **save** and you are done.

### 2. Manually

Three fields are mandatory : The name, hostname / IP and port, which is 6600 by default.

The password field is optional.

## Cover Art server configuration

This is not mandatory, but it will provide a much better experience since it allows to display albums covers, otherwise random colors will be generated for each album.

There are three required fields :

1. The hostname / IP of the cover web server
2. Port of the server
3. The filename of the cover art.

![Manual](https://static.whine.fr/images/2019/shinobu-cfg-manual.jpg)

### Example

My music is stored on my main computer and my mpd server is running on a Raspberry Pi, I'm using a NFS share to make it available on the Pi.

My music folder is organized like the following :

```
/mnt/beets
	|_/albums-artists
		|_/albums
			|_/1.track-title.ext
			|_/N.track-title.ext
			|_/cover.jpg
```

![musicfolder](https://static.whine.fr/images/2019/shinobu-music-folder.jpg)

I have a nginx server running on port 80 which serves all my covers, they are named *cover.jpg*.

So my nginx server configuration is very simple :

```
server
{
	listen 80;
	root /mnt/beets/;

	autoindex on;
	server_tokens off;
	charset utf-8;
	access_log off;

	location ~* .(jpg|jpeg|png|gif)$
	{
		expires 365d;
		add_header Cache-Control "public";
		add_header Vary Accept-Encoding;
	}
}
```
