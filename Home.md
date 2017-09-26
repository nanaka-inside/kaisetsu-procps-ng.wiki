Welcome to the kaisetsu-procps-ng wiki!

# how to build
- centos7

```
# yum install docker -y
# systemctl start docker # maybe
# docker run -p 8080:8080 tboffice/texlive2015-jenkins
```

- access to jenkins
- job settings of the shell

- todo
```
rm -rf kaisetsu-CoreUtils # not install jenkins github plugin
git clone https://github.com/nanaka-inside/kaisetsu-CoreUtils.git
cd kaisetsu-CoreUtils
# git checkout 6th
PATH=${PATH}:/usr/local/texlive/2015/bin/x86_64-linux/ make latexpdfja
```
