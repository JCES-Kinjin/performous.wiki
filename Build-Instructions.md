# FIRST BUILD
(run from home folder or whatever you want the parent folder to be)

```
sudo apt-get install git-core cmake build-essential gettext help2man \
   libepoxy-dev libsdl2-dev libcairo2-dev libpango1.0-dev librsvg2-dev \
   libboost-all-dev libavcodec-dev libavformat-dev libswscale-dev libswresample-dev \
   libpng-dev libjpeg-dev libxml++2.6-dev portaudio19-dev \
   libopencv-dev libportmidi-dev libcpprest-dev nlohmann-json3-dev libfmt-dev && \
git clone https://github.com/JCES-Kinjin/performous.git && \
cd performous && \
git submodule update --init --recursive && \
md build.gcc && \
CC=/usr/bin/gcc CXX=/usr/bin/g++ cmake -DCMAKE_BUILD_TYPE=Release -DENABLE_WEBSERVER=ON -DPERFORMOUS_VERSION="1.2" .. && \
# ADJUST THIS FOR YOUR MACHINE
make -j2 && sudo make install
```



# RE-BUILD
(run from performous folder)

```
sudo apt-get install git-core cmake build-essential gettext help2man \
   libepoxy-dev libsdl2-dev libcairo2-dev libpango1.0-dev librsvg2-dev \
   libboost-all-dev libavcodec-dev libavformat-dev libswscale-dev libswresample-dev \
   libpng-dev libjpeg-dev libxml++2.6-dev portaudio19-dev \
   libopencv-dev libportmidi-dev libcpprest-dev nlohmann-json3-dev libfmt-dev && \
git submodule update --init --recursive && \
rm build.gcc && \
md build.gcc && \
CC=/usr/bin/gcc CXX=/usr/bin/g++ cmake -DCMAKE_BUILD_TYPE=Release -DENABLE_WEBSERVER=ON -DPERFORMOUS_VERSION="1.2" .. && \
# ADJUST THIS FOR YOUR MACHINE
make -j2 && sudo make install
```