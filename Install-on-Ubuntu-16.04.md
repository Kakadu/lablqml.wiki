## Build dependencies from Ubuntu repository

```
sudo apt-get install m4 libmesa-dev
```

Install Qt with their installer, typically under `/opt/Qt`.
Replace `5.9` below, with your version.

## Setup environment

```
export PATH="/opt/Qt/5.9/gcc_64/bin":$PATH
export PKG_CONFIG_PATH="/opt/Qt/5.9/gcc_64/lib/pkgconfig"
export LD_LIBRARY_PATH="/opt/Qt/5.9/gcc_64/lib"
```

## Install `lablqml`

```
opam install lablqml
```