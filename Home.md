#Prometheus

Prometheus是一个开源的监控系统，时间序列数据库。Prometheus一个很重要的方面，它是拥有一个多维的数据模型，并且有相应的查询语言。

Prometheus简要配置文件：

	global:
	  scrape_interval: 10s
	  scrape_timeout: 10s
	  evaluation_interval: 10s
	rule_files:
	  - '/etc/alertmanager/alert.rules'
	scrape_configs:
	  - job_name: 'elk'
	    static_configs:
	      - targets: [ '10.202.129.101:9100',  '10.202.129.60:9100',  '10.202.129.106:9100' ]
	  # https://github.com/prometheus/prometheus/blob/master/documentation/examples/prometheus-kubernetes.yml#L37
	  - job_name: 'kubernetes-nodes'
	    tls_config:
	      ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
	    bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
	    kubernetes_sd_configs:
	      - role: node
	    relabel_configs:
	      - source_labels: [__address__]
	        regex: '(.*):10250'
	        replacement: '${1}:10255'
	        target_label: __address__
	        

`global`为全局配置块。`rule_files`指向告警规则配置文件。因为promethus工作在拉模型下，所以`scrape_configs`里的配置告诉prometheus从什么endpoints拉取数据。

`job_name: 'elk'`:为静态配置，直接告诉prometheus需要从哪些endpoints拉取metrics。这些endpoints上边都有运行相应的prometheus exporter，并且监听相应的端口。

`job_name: 'kubernetes-nodes'`: 为自动服务发现配置，prometheus目前支持k8s,aws等的服务发现。上述配置proemtheus可以自动的发现k8s集群中所有的node，并直接拉取metrics。

prometheus的配置具体说明[文档](https://prometheus.io/docs/operating/configuration/)

 打开 `http://your_server_ip:port/targets`,查看所有的 targets信息：
 

 
