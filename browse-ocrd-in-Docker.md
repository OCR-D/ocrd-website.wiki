# Running browse-ocrd in a Docker container

The Python package [browse-ocrd](https://github.com/hnesk/browse-ocrd) is a [GTK](https://www.gtk.org/) based viewer for OCR-D mets.xml files.

Setting up [GTK on windows](https://www.gtk.org/docs/installations/windows) is a bit tedious and tends to clutter your os with libraries.

So to test _browse-ocrd_ on windows you can put the GTK application into a Docker container and use the browser based GTK backend called [Broadway](https://developer.gnome.org/gtk3/stable/gtk-broadway.html).

## Build setup

> Note that this is just an experiment and not a production ready setup!

* We are using the [official Debian based Python 3.7 image](https://hub.docker.com/_/python) as our base image.
> The _browse-ocrd_ repository suggests using Ubuntu 18.04 (ships with Python 3.6) but also requires Python 3.7.
> So using _python:3.7_ saves us from having to install Python 3.7 on the _ubuntu:18.04_ Docker image.
* We then install the packages mentioned in the installation instructions from _browse-ocrd_ and add **libgtk-3-bin** to be able to use the Broadway backend.
* The _browse-ocrd_ installation we handle via _pip_.
> Using the _2020-resolver_ and updating _setuptools_ avoids some package installation problems.
* To setup broadway we have to set the two environment variables `GDK_BACKEND` and `BROADWAY_DISPLAY` and expose the port `8085`.
* Starting Broadway and _browse-ocrd_ is handled via a separate `init.sh`.

### Dockerfile:
```Dockerfile
FROM python:3.7

RUN apt-get update \
    && apt-get install -y --no-install-recommends libcairo2-dev libgtk-3-bin libgtk-3-dev libglib2.0-dev libgtksourceview-3.0-dev libgirepository1.0-dev gir1.2-webkit2-4.0 pkg-config cmake \
    && pip3 install -U setuptools --use-feature=2020-resolver \
    && pip3 install browse-ocrd --use-feature=2020-resolver

ENV GDK_BACKEND broadway
ENV BROADWAY_DISPLAY :5

EXPOSE 8085

COPY init.sh /init.sh
RUN chmod +x /init.sh

CMD ["/init.sh"]
```

### init.sh:
```bash
#!/usr/bin/env bash

set -x
nohup broadwayd :5 &
browse-ocrd /data/mets.xml
```

### Build and run
You can then build and run the container:
```bash
docker build --tag browse-ocrd .
WORKSPACE=/path/to/your/data
docker run -it --rm -v ${WORKSPACE}:/data -w /data -p 8085:8085 browse-ocrd 
```

Open the application with your browser on http://localhost:8085.

**Source:** https://gist.github.com/b2m/d29c9e5dba9658bb3e5aad6d6d93c3bb