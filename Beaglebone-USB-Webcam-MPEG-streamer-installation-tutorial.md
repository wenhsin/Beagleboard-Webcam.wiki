
### sudo apt-get install g++ curl pkg-config libv4l-dev libjpeg-dev build-essential libssl-dev vim cmake
### sudo apt-get install imagemagick
### wget https://github.com/shrkey/mjpg-streamer/raw/master/mjpg-streamer.tar.gz
### tar -xvf ./mjpg-streamer.tar.gz
### cd mjpg-streamer
### make
### sudo make install
### ./mjpg_streamer -i "./input_uvc.so -y -n" -o "./output_http.so -w ./www"

# open browser
http://192.168.0.102:8080/stream.html


# How to Enable /etc/rc.local with Systemd
### sudo systemctl status rc-local
### sudo systemctl enable rc-local
### vim ~/stream_start.sh
### //add me [start]----------------
### cd /home/ubuntu/mjpg-streamer
### ./mjpg_streamer -i "./input_uvc.so -y -n" -o "./output_http.so -w ./www"
### //add me [end]------------------
### chmod +x ~/stream_start.sh

### vim /etc/rc.local
### //add me [start]----------------
### sleep 20
### echo "[START] Streaming deamon" > /dev/kmsg
### sh /home/ubuntu/stream_start.sh &
### //add me [end]------------------

# REF
1. https://embeddedtweaks.wordpress.com/2015/04/02/beaglebone-usb-webcam-mpeg-streamer-installation-tutorial/
2. http://blake31113.github.io/2014/07/10/[%E5%88%86%E4%BA%AB][Raspberry-Pi-%E6%A8%B9%E8%8E%93%E6%B4%BE][Ras-PI-+-Webcam-+-MJPG-streamer-%E5%8D%B3%E6%99%82%E7%9B%A3%E6%8E%A7%E5%BD%B1%E8%B1%A1]/
3. https://www.linuxbabe.com/linux-server/how-to-enable-etcrc-local-with-systemd