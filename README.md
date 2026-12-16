# Hi, I'm Swayam

I'm a final year Computer Science student in Bengaluru, graduating in July 2027. I build Python services and work with Linux, PostgreSQL and AWS.

I like figuring out what happens when something goes wrong. That started with a Flask process I could crash on purpose. Getting it running again led to a second project about keeping enough evidence to explain the outage.

[LinkedIn](https://www.linkedin.com/in/swayam-h) · [Email](mailto:SwayamHiremath@outlook.com)

## Selected projects

<table>
<tr>
<td width="42%"><a href="https://github.com/sevenhiremath/self-healing-infrastructure"><img src="https://raw.githubusercontent.com/sevenhiremath/self-healing-infrastructure/main/docs/architecture.svg" width="340" alt="AWS request path across two availability zones"></a></td>
<td><strong><a href="https://github.com/sevenhiremath/self-healing-infrastructure">Self healing infrastructure</a></strong><br><br>
What survives a restart? I used systemd to restart Flask and Terraform to configure EC2 replacement. The local experiment shows why a healthy response can hide lost state.<br><br>
<a href="https://github.com/sevenhiremath/self-healing-infrastructure#try-it-locally">Run the experiment</a> · <a href="https://github.com/sevenhiremath/self-healing-infrastructure/blob/main/terraform/main.tf">Read the Terraform</a></td>
</tr>
<tr>
<td><a href="https://github.com/sevenhiremath/incidentlens"><img src="https://raw.githubusercontent.com/sevenhiremath/incidentlens/main/docs/list-performance.svg" width="340" alt="PostgreSQL query count and response time comparison"></a></td>
<td><strong><a href="https://github.com/sevenhiremath/incidentlens">IncidentLens</a></strong><br><br>
A Django service that links failed checks, application errors and recovery events. I traced repeated queries to a filter inside the service list. A page went from 29 queries to 3, cutting p95 response time by 49.5% in a synthetic PostgreSQL benchmark.<br><br>
<a href="https://github.com/sevenhiremath/incidentlens/blob/main/docs/demo.md">See the outage walkthrough</a> · <a href="https://github.com/sevenhiremath/incidentlens/blob/main/docs/performance.md">Verify the numbers</a></td>
</tr>
<tr>
<td><a href="https://github.com/sevenhiremath/edge-Interview-analysis-main-"><img src="https://raw.githubusercontent.com/sevenhiremath/edge-Interview-analysis-main-/main/docs/dashboard.jpg" width="340" alt="Interview dashboard with fictional sample data"></a></td>
<td><strong><a href="https://github.com/sevenhiremath/edge-Interview-analysis-main-">Edge Interview Analytics</a></strong><br><br>
My final year project runs on a CPU. It lines up transcript words with speaker segments so an interviewer’s question and a candidate’s answer can be measured separately. The preview uses fictional data.<br><br>
<a href="https://github.com/sevenhiremath/edge-Interview-analysis-main-#how-a-word-gets-a-speaker">Follow one word</a> · <a href="https://github.com/sevenhiremath/edge-Interview-analysis-main-/blob/main/scripts/check_alignment.py">Inspect the tests</a></td>
</tr>
</table>

## Earlier work

[Speech prototype with Vosk](https://github.com/sevenhiremath/edge-interview-analytics-prototype) · [Flutter contacts app](https://github.com/sevenhiremath/contacts-app-flutter)
