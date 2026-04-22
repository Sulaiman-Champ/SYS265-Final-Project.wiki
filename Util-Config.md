<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Util</h1>
<p>Util is an internal management box running on the <code>degenerates.local</code> domain, reachable at <code>172.16.1.15</code>. It serves as the central point of control for infrastructure automation and observability within the environment. Administrative access for Ansible-based automation is provided through the <code>deployer</code> user account, which is used to manage configuration and provisioning tasks across the fleet.</p>
<p>The primary services hosted on Util are Prometheus and Node Exporter, which together provide infrastructure-wide metrics collection and monitoring.</p>
<hr>
<h2>System Details</h2>

Property | Value
-- | --
Hostname | util
IP Address | 172.16.1.15
Domain | degenerates.local
OS | Ubuntu
Ansible User | deployer


<hr>
<h2>Prometheus Installation</h2>
<p>Prometheus is deployed on Util using an Ansible playbook that leverages the <code>prometheus.prometheus</code> collection. The installation includes both the Prometheus server and Node Exporter. Prometheus listens on port <code>9090</code>, and Node Exporter listens on port <code>9100</code>. Metrics data is retained for 15 days before being automatically purged.</p>
<p>The Prometheus configuration file is located at <code>/etc/prometheus/prometheus.yml</code>. This file defines scrape jobs and targets, including the local Prometheus instance, the local Node Exporter, and additional Linux hosts in the environment.</p>
<p>The scrape configuration includes two jobs: <code>prometheus</code>, which scrapes Prometheus's own internal metrics from <code>localhost:9090</code>, and <code>node</code>, which scrapes Node Exporter metrics from all managed Linux hosts on port <code>9100</code>. Additional Linux targets are appended to the <code>node</code> job automatically during provisioning.</p>
<hr>
<h2>How Prometheus Works</h2>
<p>Prometheus is a pull-based monitoring system. Rather than having each host push data to a central server, Prometheus reaches out on a schedule and collects metrics from configured endpoints called <em>targets</em>. Each target exposes a <code>/metrics</code> HTTP endpoint that Prometheus scrapes at a regular interval, typically every 15 seconds.</p>
<p>Metrics collected from these targets are stored in a local time-series database on the Util box. Each metric is identified by a name and a set of labels, which are key-value pairs that add context such as the hostname, job name, or interface name. This structure makes it possible to query for very specific slices of data across many hosts.</p>
<p>Queries are written in PromQL (Prometheus Query Language), a purpose-built expression language for working with time-series data. PromQL queries can filter by label, aggregate across multiple targets, compute rates of change, and much more. The Prometheus web UI at <code>http://172.16.1.15:9090</code> provides a built-in query interface for running and visualizing PromQL expressions.</p>
<hr>
<p>The Prometheus web UI is available at the following address from within the network:</p>
<pre><code>http://172.16.1.15:9090
</code></pre>
<p>The Node Exporter metrics endpoint can be accessed directly for inspection:</p>
<pre><code>http://172.16.1.15:9100/metrics
</code></pre>
<p>The readiness endpoint can be used to confirm Prometheus is healthy and fully initialized:</p>
<pre><code>http://172.16.1.15:9090/-/ready
</code></pre>
<hr>
<h2>Basic PromQL Queries</h2>
<p>The following queries can be used to validate the Prometheus installation and explore collected metrics. They are designed to be run directly in the Prometheus web UI.</p>
<h3>Target Status</h3>
<p>This query returns the current up/down status of all scrape targets. A value of <code>1</code> means the target is reachable; <code>0</code> means it is not.</p>
<pre><code class="language-promql">up
</code></pre>
<p>To check only targets belonging to the <code>node</code> job:</p>
<pre><code class="language-promql">up{job="node"}
</code></pre>
<h3>CPU Usage</h3>
<p>This query returns the per-CPU idle percentage across all instances, which can be used to derive overall CPU load. Lower values indicate higher utilization.</p>
<pre><code class="language-promql">rate(node_cpu_seconds_total{mode="idle"}[5m])
</code></pre>
<p>To express CPU usage as a percentage across all cores for a specific instance:</p>
<pre><code class="language-promql">100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
</code></pre>
<h3>Memory Usage</h3>
<p>This query shows the amount of memory currently available (free + cached + buffers) on each target in bytes:</p>
<pre><code class="language-promql">node_memory_MemAvailable_bytes
</code></pre>
<p>To express used memory as a percentage of total memory:</p>
<pre><code class="language-promql">100 * (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes))
</code></pre>
<h3>Disk Usage</h3>
<p>This query returns the percentage of used disk space on the root filesystem for each target:</p>
<pre><code class="language-promql">100 - ((node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100)
</code></pre>
<h3>Network Traffic</h3>
<p>These queries return inbound and outbound network throughput in bytes per second, averaged over a 5-minute window. Replace <code>eth0</code> with the relevant interface name if needed.</p>
<pre><code class="language-promql">rate(node_network_receive_bytes_total{device="eth0"}[5m])
</code></pre>
<pre><code class="language-promql">rate(node_network_transmit_bytes_total{device="eth0"}[5m])
</code></pre>
<h3>Prometheus Self-Metrics</h3>
<p>This query returns the total number of time series currently stored in the local Prometheus database, which is useful for confirming data is being ingested correctly:</p>
<pre><code class="language-promql">prometheus_tsdb_head_series
</code></pre>
<p>This query returns the total number of successful scrapes performed since Prometheus started:</p>
<pre><code class="language-promql">prometheus_target_scrapes_sample_post_metric_relabeling_count_total
</code></pre>
<hr>
<h2>Notes</h2>
<p>Prometheus configuration changes should be made through the Ansible playbook rather than by editing <code>/etc/prometheus/prometheus.yml</code> directly. Manual changes may be overwritten on the next playbook run.</p>
<p>The <code>deployer</code> user account should not be used for interactive sessions. All management tasks targeting Util or other hosts in the environment should be performed through Ansible.</p></body></html><!--EndFragment-->
</body>
</html>