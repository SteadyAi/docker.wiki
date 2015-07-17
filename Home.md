Welcome to the docker wiki!

\------------------base
创建安装了etcd程序的模板机
#mkdir -p /data/etcd/
#cd /data/etcd
#vim Dockerfile
Dockerfile内容如下：
FROM docker.io/centos:centos6
MAINTAINER awp awp@tecul.com

RUN mkdir -p /usr/local/Download

RUN yum install -y tar

COPY etcd-v2.1.0-alpha.0-linux-amd64.tar.gz /usr/local/Download/

RUN cd /usr/local/Download && tar xzvf etcd-v2.1.0-alpha.0-linux-amd64.tar.gz && mv etcd-v2.1.0-alpha.0-linux-amd64 /usr/local/

RUN cd /usr/local/etcd-v2.1.0-alpha.0-linux-amd64 && cp etcd* /usr/local/bin/

CMD [ "/bin/bash" ]
#docker build -t etcd/base .


\\------------------单机测试--------------------\\

\------------------infra0
#mkdir -p /data/etcd/infra0 
#cd /data/etcd/infra0
#vim Dockerfile
Dockerfile内容如下：
FROM etcd/base
MAINTAINER awp awp@tecul.com

EXPOSE 2380
EXPOSE 2381
EXPOSE 2382
EXPOSE 2379
EXPOSE 2378
EXPOSE 2377
EXPOSE 4001
EXPOSE 4002
EXPOSE 4003
#docker build -t etcdcluster/infra0 .

#sudo docker run -itd  --name infra0 -p 2380:2380 -p 2379:2379 -p 4001:4001 etcdcluster/infra0 /bin/bash
#pipework br0 infra0  10.0.17.43/20@10.0.17.10
#docker attach infra0
#etcd -name infra0 -advertise-client-urls http://10.0.17.43:2379,http://10.0.17.43:4001 -listen-client-urls http://0.0.0.0:2379,http://0.0.0.0:4001 -initial-advertise-peer-urls http://10.0.17.43:2380 -listen-peer-urls http://0.0.0.0:2380 -initial-cluster-token etcd-cluster-1 -initial-cluster infra0=http://10.0.17.43:2380 -initial-cluster-state new


\------------------client
#mkdir -p /data/etcd/client
#cd /data/etcd/client
#vim Dockerfile
Dockerfile内容如下：
FROM etcd/base
MAINTAINER awp awp@tecul.com

EXPOSE 2380
EXPOSE 2381
EXPOSE 2382
#docker build -t etcdcluster/client .

#sudo docker run -itd  --name client  etcdcluster/client /bin/bash
#pipework br0 client  10.0.17.47/20@10.0.17.10
#docker attach client

使用以下命令测试是否成功
#curl -L http://10.0.17.43:2379/v2/keys           //在客户端测试是否连通
{"action":"get","node":{"dir":true}}             //得到的结果
#etcdctl -C http://10.0.17.43:2379 member list         //在客户端测试是否连通
82aa6a052d047c9a: name=infra0 peerURLs=http://10.0.17.43:2380 clientURLs=http://10.0.17.43:2379,http://10.0.17.43:4001               //得到的结果
#etcdctl -C http://10.0.17.43:4001 member list        //在客户端测试是否连通
82aa6a052d047c9a: name=infra0 peerURLs=http://10.0.17.43:2380 clientURLs=http://10.0.17.43:2379,http://10.0.17.43:4001                 //得到的结果


\\-------------------集群测试--------------------\\    删除单机测试中infra0的容器和镜像,按照下面步骤重新新建，客户端不用删除
\------------------infra0
#mkdir -p /data/etcd/infra0
#cd /data/etcd/infra0
#vim Dockerfile
Dockerfile内容如下：
FROM etcd/base
MAINTAINER awp awp@tecul.com

EXPOSE 2380
EXPOSE 2381
EXPOSE 2382
EXPOSE 2379
EXPOSE 2378
EXPOSE 2377
EXPOSE 4001
EXPOSE 4002
EXPOSE 4003
#docker build -t etcdcluster/infra0 .

#sudo docker run -itd  --name infra0 -p 2380:2380 -p 2379:2379 -p 4001:4001 etcdcluster/infra0 /bin/bash
#pipework br0 infra0  10.0.17.43/20@10.0.17.10
#docker attach infra0
#etcd -name infra0 -advertise-client-urls http://10.0.17.43:2379,http://10.0.17.43:4001 -listen-client-urls http://0.0.0.0:2379,http://0.0.0.0:4001 -initial-advertise-peer-urls http://10.0.17.43:2380 -listen-peer-urls http://0.0.0.0:2380 -initial-cluster-token etcd-cluster-1 -initial-cluster infra0=http://10.0.17.43:2380,infra1=http://10.0.17.44:2381,infra2=http://10.0.17.45:2382 -initial-cluster-state new
#curl -L http://10.0.17.43:2379/v2/keys    //在客户端测试是否连通

\------------------infra1
#mkdir -p /data/etcd/infra1
#cd /data/etcd/infra1
#vim Dockerfile
Dockerfile内容如下：
FROM etcd/base
MAINTAINER awp awp@tecul.com

EXPOSE 2380
EXPOSE 2381
EXPOSE 2382
EXPOSE 2379
EXPOSE 2378
EXPOSE 2377
EXPOSE 4001
EXPOSE 4002
EXPOSE 4003
#docker build -t etcdcluster/infra1 .

#sudo docker run -itd  --name infra1 -p 2381:2381 -p 2378:2378 -p 4002:4002 etcdcluster/infra1 /bin/bash
#pipework br0 infra1  10.0.17.44/20@10.0.17.10
#docker attach infra1
#etcd -name infra1 -advertise-client-urls http://10.0.17.44:2378,http://10.0.17.44:4002 -listen-client-urls http://0.0.0.0:2378,http://0.0.0.0:4002 -initial-advertise-peer-urls http://10.0.17.44:2381 -listen-peer-urls http://0.0.0.0:2381 -initial-cluster-token etcd-cluster-1 -initial-cluster infra0=http://10.0.17.43:2380,infra1=http://10.0.17.44:2381,infra2=http://10.0.17.45:2382 -initial-cluster-state new
#curl -L http://10.0.17.44:2378/v2/keys          //在客户端测试是否连通

\------------------infra2
#mkdir -p /data/etcd/infra2
#cd /data/etcd/infra2
#vim Dockerfile
Dockerfile内容如下：
FROM etcd/base
MAINTAINER awp awp@tecul.com

EXPOSE 2380
EXPOSE 2381
EXPOSE 2382
EXPOSE 2379
EXPOSE 2378
EXPOSE 2377
EXPOSE 4001
EXPOSE 4002
EXPOSE 4003
#docker build -t etcdcluster/infra2 .

#sudo docker run -itd  --name infra2 -p 2382:2382 -p 2377:2377 -p 4003:4003 etcdcluster/infra2 /bin/bash
#pipework br0 infra2  10.0.17.45/20@10.0.17.10
#docker attach infra2
#etcd -name infra2 -advertise-client-urls http://10.0.17.45:2377,http://10.0.17.45:4003 -listen-client-urls http://0.0.0.0:2377,http://0.0.0.0:4003 -initial-advertise-peer-urls http://10.0.17.45:2382 -listen-peer-urls http://0.0.0.0:2382 -initial-cluster-token etcd-cluster-1 -initial-cluster infra0=http://10.0.17.43:2380,infra1=http://10.0.17.44:2381,infra2=http://10.0.17.45:2382 -initial-cluster-state new
#curl -L http://10.0.17.45:2377/v2/keys                //在客户端测试是否连通


#etcdctl -C http://10.0.17.43:2379,http://10.0.17.44:2378,http://10.0.17.45:2377 member list  //在客户端查看集群信息


\------------------proxy1
#mkdir -p /data/etcd/client
#cd /data/etcd/proxy1
#vim Dockerfile
Dockerfile内容如下：
FROM etcd/base
MAINTAINER awp awp@tecul.com

EXPOSE 2380
EXPOSE 2381
EXPOSE 2382
EXPOSE 8080
EXPOSE 4001
EXPOSE 2379
#docker build -t etcdcluster/proxy1 .

#sudo docker run -itd  --name proxy1 -p 8080:8080 etcdcluster/proxy1 /bin/bash
#pipework br0 proxy1  10.0.17.46/20@10.0.17.10
#docker attach proxy1
#etcd -name proxy1 -proxy=on -bind-addr 10.0.17.46:8080 -initial-cluster 'infra0=http://10..0.17.43:2380,infra1=http://10.0.17.44:2381,infra2=http://10.0.17.45:2382'


#curl -L http://10.0.17.46:8020/v2/keys     //在客户端测试是否连通代理服务器
#etcdctl -C http://10.0.17.46:8020 member list       //在客户端通过代理服务器查看集群信息