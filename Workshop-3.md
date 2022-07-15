# Use cases
### 1
- implement more servers
- in case of high cpu load / unavailable -> client should switch server

### 2
- interpret CMSD header on client side to achieve for example better playback and bandwidth utilization
	- therefore interpret information about, estimated throughput or cache status
- then maybe adapt bitrate or switch to another origin server

### extra
- gather information like latency, bandwidth usage, throughput... and display in GUI
- also look at working draft

<br>

# other
- which metrics to compare -> "initial findings"
- avg bandwidth, bitrate -> switching between qualities 

***

# tasks
- insert n parameter (Origin identifier)
  - therefore somehow get the current uri
  - maybe get variables from nginx conf

- tell the client to switch server (url)

- grafana: https://grafana.com/blog/2021/06/16/using-grafana-to-measure-the-health-of-your-nginx-instances-with-nginx-instance-manager/

- adapting bitrate
  - find out where dash js adapts bitrate

***

# presentation
## part 1
- recap
- last workshop evaluted 2 projects (NUStreaming and unified media)
- decided adjust NUStreaming
- recap on NUStreaming -> what have they done, what is the conclusion/outcome

## part 2
- how we adjusted NUStreaming
- what usecases we implemented
- how 

## part 3
- demo

