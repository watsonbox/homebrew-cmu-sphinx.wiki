Example installation steps on fresh Yosemite 10.10.2 installation upgraded to 10.10.3.

## Homebrew Preparation

```
$ brew list
autoconf	ffmpeg		lame		libksba		libvo-aacenc	openssl		readline	x264
automake	git		libgpg-error	libtool		libyaml		pkg-config	rtmpdump	xvid

$ brew update
Updated Homebrew from 2dc5c414 to 716e4dc5.
==> New Formulae
...
==> Updated Formulae
...
==> Deleted Formulae
...

$ brew doctor
Please note that these warnings are just used to help the Homebrew maintainers
with debugging if you file an issue. If everything you use Homebrew for is
working fine: please don't worry and just ignore them. Thanks!

Warning: Your Xcode (6.1.1) is outdated
Please update to Xcode 6.3.1.
Xcode can be updated from the App Store.
```

## Add Homebrew Tap

```
$ brew tap watsonbox/cmu-sphinx
==> Tapping watsonbox/cmu-sphinx
Cloning into '/usr/local/Library/Taps/watsonbox/homebrew-cmu-sphinx'...
remote: Counting objects: 7, done.
remote: Compressing objects: 100% (7/7), done.
remote: Total 7 (delta 1), reused 3 (delta 0), pack-reused 0
Unpacking objects: 100% (7/7), done.
Checking connectivity... done.
Warning: Could not create link for watsonbox/cmu-sphinx/cmu-pocketsphinx, as it
conflicts with Homebrew/homebrew/cmu-pocketsphinx. You will need to use the
fully-qualified name when referring this formula, e.g.
  brew install watsonbox/cmu-sphinx/cmu-pocketsphinx
Warning: Could not create link for watsonbox/cmu-sphinx/cmu-sphinxbase, as it
conflicts with Homebrew/homebrew/cmu-sphinxbase. You will need to use the
fully-qualified name when referring this formula, e.g.
  brew install watsonbox/cmu-sphinx/cmu-sphinxbase
Tapped 3 formulae (33 files, 136K)
```


## cmu-sphinxbase

```
$ brew install --HEAD watsonbox/cmu-sphinx/cmu-sphinxbase
==> Installing cmu-sphinxbase from watsonbox/homebrew-cmu-sphinx
==> Installing dependencies for cmu-sphinxbase: flac, libogg, libvorbis, libsndfile, libsamplerate, pcre, swig
==> Installing cmu-sphinxbase dependency: flac
==> Downloading https://homebrew.bintray.com/bottles/flac-1.3.1.yosemite.bottle.tar.gz
######################################################################## 100.0%
==> Pouring flac-1.3.1.yosemite.bottle.tar.gz
🍺  /usr/local/Cellar/flac/1.3.1: 50 files, 2.4M
==> Installing cmu-sphinxbase dependency: libogg
==> Downloading https://homebrew.bintray.com/bottles/libogg-1.3.2.yosemite.bottle.tar.gz
######################################################################## 100.0%
==> Pouring libogg-1.3.2.yosemite.bottle.tar.gz
🍺  /usr/local/Cellar/libogg/1.3.2: 95 files, 672K
==> Installing cmu-sphinxbase dependency: libvorbis
==> Downloading https://homebrew.bintray.com/bottles/libvorbis-1.3.5.yosemite.bottle.tar.gz
######################################################################## 100.0%
==> Pouring libvorbis-1.3.5.yosemite.bottle.tar.gz
🍺  /usr/local/Cellar/libvorbis/1.3.5: 155 files, 2.6M
==> Installing cmu-sphinxbase dependency: libsndfile
==> Downloading https://homebrew.bintray.com/bottles/libsndfile-1.0.25.yosemite.bottle.1.tar.gz
######################################################################## 100.0%
==> Pouring libsndfile-1.0.25.yosemite.bottle.1.tar.gz
🍺  /usr/local/Cellar/libsndfile/1.0.25: 47 files, 1.8M
==> Installing cmu-sphinxbase dependency: libsamplerate
==> Downloading http://www.mega-nerd.com/SRC/libsamplerate-0.1.8.tar.gz
######################################################################## 100.0%
==> Patching
patching file examples/audio_out.c
==> ./configure --prefix=/usr/local/Cellar/libsamplerate/0.1.8
==> make install
🍺  /usr/local/Cellar/libsamplerate/0.1.8: 26 files, 3.1M, built in 31 seconds
==> Installing cmu-sphinxbase dependency: pcre
==> Downloading https://homebrew.bintray.com/bottles/pcre-8.37.yosemite.bottle.tar.gz
######################################################################## 100.0%
==> Pouring pcre-8.37.yosemite.bottle.tar.gz
🍺  /usr/local/Cellar/pcre/8.37: 146 files, 5.9M
==> Installing cmu-sphinxbase dependency: swig
==> Downloading https://homebrew.bintray.com/bottles/swig-3.0.5.yosemite.bottle.tar.gz
######################################################################## 100.0%
==> Pouring swig-3.0.5.yosemite.bottle.tar.gz
🍺  /usr/local/Cellar/swig/3.0.5: 727 files, 7.1M
==> Installing cmu-sphinxbase
==> Cloning https://github.com/cmusphinx/sphinxbase.git
Cloning into '/Library/Caches/Homebrew/cmu-sphinxbase--git'...
remote: Counting objects: 423, done.
remote: Compressing objects: 100% (359/359), done.
remote: Total 423 (delta 79), reused 206 (delta 42), pack-reused 0
Receiving objects: 100% (423/423), 2.48 MiB | 2.62 MiB/s, done.
Resolving deltas: 100% (79/79), done.
Checking connectivity... done.
==> Checking out branch master
==> ./autogen.sh
==> ./configure --prefix=/usr/local/Cellar/cmu-sphinxbase/HEAD
==> make install
==> Caveats
Python modules have been installed and Homebrew's site-packages is not
in your Python sys.path, so you will not be able to import the modules
this formula installed. If you plan to develop with these modules,
please run:
  mkdir -p /Users/hwilson/Library/Python/2.7/lib/python/site-packages
  echo 'import site; site.addsitedir("/usr/local/lib/python2.7/site-packages")' >> /Users/hwilson/Library/Python/2.7/lib/python/site-packages/homebrew.pth
==> Summary
🍺  /usr/local/Cellar/cmu-sphinxbase/HEAD: 70 files, 1.5M, built in 56 seconds
```

## cmu-pocketsphinx

```
brew install --HEAD watsonbox/cmu-sphinx/cmu-pocketsphinx
==> Installing cmu-pocketsphinx from watsonbox/homebrew-cmu-sphinx
==> Cloning https://github.com/cmusphinx/pocketsphinx.git
Cloning into '/Library/Caches/Homebrew/cmu-pocketsphinx--git'...
remote: Counting objects: 311, done.
remote: Compressing objects: 100% (292/292), done.
remote: Total 311 (delta 50), reused 157 (delta 17), pack-reused 0
Receiving objects: 100% (311/311), 28.67 MiB | 8.25 MiB/s, done.
Resolving deltas: 100% (50/50), done.
Checking connectivity... done.
==> Checking out branch master
==> ./autogen.sh
==> ./configure --prefix=/usr/local/Cellar/cmu-pocketsphinx/HEAD
==> make install
==> Caveats
Python modules have been installed and Homebrew's site-packages is not
in your Python sys.path, so you will not be able to import the modules
this formula installed. If you plan to develop with these modules,
please run:
  mkdir -p /Users/hwilson/Library/Python/2.7/lib/python/site-packages
  echo 'import site; site.addsitedir("/usr/local/lib/python2.7/site-packages")' >> /Users/hwilson/Library/Python/2.7/lib/python/site-packages/homebrew.pth
==> Summary
🍺  /usr/local/Cellar/cmu-pocketsphinx/HEAD: 35 files, 34M, built in 65 seconds
```

## cmu-sphinxtrain

```
$ brew install --HEAD watsonbox/cmu-sphinx/cmu-sphinxtrain
==> Installing cmu-sphinxtrain from watsonbox/homebrew-cmu-sphinx
==> Cloning https://github.com/cmusphinx/sphinxtrain.git
Cloning into '/Library/Caches/Homebrew/cmu-sphinxtrain--git'...
remote: Counting objects: 1613, done.
remote: Compressing objects: 100% (1206/1206), done.
remote: Total 1613 (delta 372), reused 1282 (delta 225), pack-reused 0
Receiving objects: 100% (1613/1613), 8.40 MiB | 5.19 MiB/s, done.
Resolving deltas: 100% (372/372), done.
Checking connectivity... done.
==> Checking out branch master
==> ./autogen.sh
==> ./configure --prefix=/usr/local/Cellar/cmu-sphinxtrain/HEAD
==> make install
🍺  /usr/local/Cellar/cmu-sphinxtrain/HEAD: 237 files, 4.9M, built in 83 seconds
```

## Test

```
$ pocketsphinx_continuous -inmic yes
```